# 2) 기술 스펙과 구현 규칙

이 문서는 현재 Lecture Auto가 실제로 사용하는 런타임, 의존성, 데이터 경계와 변경 규칙을 정의한다.

## A. Runtime / packaging

- **언어**: Python 3.11+
- **빌드**: setuptools, `pyproject.toml`
- **배포 entry point**: `lecture-auto`, `lecture_auto`, `lecture-auto-gui`
- **CLI**: Typer
- **TUI**: questionary
- **GUI**: PySide6
- **테스트**: pytest, 선택적으로 pytest-qt
- **플랫폼**: macOS ARM64, Windows x86_64, Linux x86_64/ARM64의 네이티브 GUI 빌드를 지원한다. 교차 컴파일은 지원하지 않는다.
- **macOS 미디어 도구**: 배포 앱은 ARM64 FFmpeg/FFprobe를 `Contents/MacOS/bin`에 포함한다. 빌드 스크립트는 고정된 소스와 checksum으로 GPL/nonfree 기능을 끈 바이너리를 준비하고 AVFoundation, MP3, 외부 Homebrew dylib 비의존성을 검증한다.
- **Windows/Linux 미디어 도구**: 월말 보존되는 고정 BtbN LGPL 빌드와 SHA-256을 사용한다. Windows는 DirectShow, Linux는 PulseAudio 또는 ALSA 입력과 MP3 지원을 검증하며 FFmpeg 라이선스와 소스 정보를 앱에 포함한다.
- **LibreOffice 애드온**: macOS, Windows, Linux에서 설정 또는 CLI로 사용자 runtime에 별도 설치하며 기존 시스템 설치도 탐색한다. 공식 설치 파일의 SHA-256을 검증하고 실행 검증 후 활성화한다. 전체 AI 설치와 Python runtime 제거는 LibreOffice를 변경하지 않는다.
- **데스크톱 패키징**: 모든 플랫폼은 Nuitka standalone 빌드에서 구조화 노트 템플릿, add-on worker, `uv`, FFmpeg/FFprobe를 같은 상대 경로로 포함한다. Windows는 Inno Setup installer를, Linux는 tar.gz와 선택적 AppImage를 생성한다.
- **macOS 빌드 경로/이름**: 빌드 출력은 `build/macos`, 배포 번들은 `Lecture Auto.app`으로 고정한다. `BUILD_DIR` 환경변수나 버전명을 출력 경로/번들명에 반영하지 않는다. 버전은 앱 metadata로만 구분하며 설치 대상 `/Applications/Lecture Auto.app`과 같은 이름을 사용한다. 빌드 출력의 앱이 실행 중이면 덮어쓰지 않는다.
- **macOS 개발 버전**: `scripts/build_macos_app.sh [--install] [--version X.Y.Z-label]`로 빌드 표시 버전을 지정한다. 옵션 순서는 자유이며 생략하면 `pyproject.toml` 버전을 사용한다. 잘못된 인수는 환경 변경 전에 거부한다. 원본 프로젝트 버전은 변경하지 않고 앱의 `LectureAutoDisplayVersion`과 `build/macos/build-metadata.json`에 전체 표시 버전을 기록한다. macOS 표준 숫자 버전 필드는 `X.Y.Z`로 유지하고 GUI는 번들의 표시 버전을 우선한다. plist 변경 후 다시 서명한 다음 패키징 smoke를 실행한다. 앱 이름·출력·설치 경로는 버전 인수와 관계없이 동일하다.
- **macOS 재설치**: macOS 앱은 패키징 호환성이 검증된 ARM64 Python 3.11로만 빌드한다. 실행 중인 설치본은 녹음과 백그라운드 작업 보호를 위해 빌드 전에 감지하고 교체하지 않는다. 닫힌 기존 앱은 새 번들을 임시 경로에 복사하고 서명 및 Ollama 경로 GUI smoke launch를 검증한 뒤 교체한다. 복사나 검증에 실패하면 기존 설치본을 보존한다.
- **데스크톱 제공 방식**: 버전 태그는 Windows x86_64 installer, Linux x86_64 AppImage/portable archive와 SHA-256 목록을 GitHub Release에 게시한다. macOS 로컬 앱은 ad-hoc 서명이고 Windows/Linux 배포본도 코드 서명되지 않는다.

## B. 계층별 구현 규칙

### Entry points

`cli.py`, `tui.py`, `gui/`는 사용자 입력을 검증하고 서비스 메서드를 호출한 뒤 결과를 표현한다. 세션 상태 전이, 파일 경로 계산, provider 선택 같은 업무 규칙을 새로 복제하지 않는다.

GUI 설정 화면은 콤보·체크·숫자 변경을 짧게 debounce한 뒤 자동 저장하고 서비스를 갱신한다. 텍스트 설정은 편집 완료 시 자동 적용한다. 화면을 초기값으로 채우는 동안 발생한 signal은 저장을 유발하지 않으며, 별도의 하단 저장 버튼을 요구하지 않는다.
LLM 설정은 provider별 마지막 모델명을 `llm_models`에 저장한다. CLI/TUI/GUI에서 provider를 바꾸면 해당 모델을 복원하고 기록이 없는 provider에는 기본 모델을 사용한다. 기존의 `llm_model_name`은 활성 provider 모델로 호환하며 환경변수 override를 적용한다.

녹음 중이거나 녹음을 종료 처리 중인 세션의 오디오는 아직 확정된 입력이 아니므로 가져오기, 볼륨/노이즈 보정, 전사를 실행하지 않는다. GUI는 해당 작업을 비활성화하고 서비스도 같은 규칙을 검증한다.

GUI의 전사(API/local)와 LLM 작업(전사문 정제·노트 미리보기/저장)은 각각 독립된 FIFO 대기열에서 요청 순서대로 하나씩 실행한다. 두 대기열은 동시에 실행할 수 있다. 같은 세션의 후속 요청도 대기열에 등록하며,
실패·취소 후에도 다음 요청을 계속 처리한다. 대기 중인 취소 요청은 실행하지 않는다.
녹음 시작/중지, 오디오 가져오기, 볼륨 보정, 노이즈 제거는 별도 실행 풀을 사용해
전사 및 LLM 대기열을 기다리거나 녹음이 끝날 때까지 두 대기열을 막지 않는다.
앱 종료 시 실행 중·대기 중 작업을 모두 취소하며 대기열은 재시작 시 복원하지 않는다.

### Application and services

`application.py`가 설정과 의존성을 조립한다. `SessionService`는 세션 생성/수정/삭제, 녹음, 자료 import, 전사, 정제, 요약의 orchestration과 상태 규칙을 소유한다. `LibraryService`는 생성물 탐색과 열기를 소유한다.

### Runtime and adapters

- STT는 API(`Deepgram`, OpenAI-compatible)와 local(`faster-whisper`)을 adapter로 분리한다.
- local faster-whisper의 device/compute/batch/VAD/beam/thread 설정은 `STTConfig`와
  worker request를 거친다. 앱 프로세스는 CTranslate2/faster-whisper를 직접 import하지 않는다.
  로컬 전사는 격리된 프로세스에서 PyAV로 16kHz 단일 채널 오디오를 디코딩한다.
  프레임의 채널/형식이 변경되면 해당 구간을 마무리하고 리샘플러를 교체해
  모노 오디오로 이어 붙인다. PyAV 오류·충돌이 발생하면 앱의 FFmpeg로 재시도한다.
  raw STT metadata에 실제 디코딩 경로를 기록하며 재전사에도 같은 오디오를 재사용한다.
- `device=auto`, `compute_type=auto`는 worker가 실제 CTranslate2 capability를 조회해
  선택한다. CUDA 초기화 실패는 CPU로 숨겨서 fallback하지 않고 해결 방법과 함께 실패시킨다.
- batch inference는 VAD가 켜진 경우만 허용한다. 메모리 부족이면 batch를 절반씩 줄여
  재시도하고 실제 batch와 재시도 횟수를 결과 metadata에 기록한다.
- local Whisper worker는 앱 프로세스와 분리된 장수 JSONL 프로세스로 실행한다.
  모델명/device/compute/thread별 인스턴스를 최대 2개 LRU로 재사용하며 기본 300초
  idle timeout, 명시적 unload, 취소·timeout·crash·앱 종료 시 프로세스 정리를 지원한다.
  추가 전사는 앞 요청이 끝날 때까지 기다리며 병렬 단발 worker를 만들지 않는다.
  대기 중인 요청의 취소는 실행 중인 worker를 종료하지 않고, 실행 실패 후 다음
  요청은 새 worker를 사용한다. idle 정리는 worker 잠금을 획득한 상태에서만 수행한다.
- CPU `cpu_threads=0`은 worker가 물리 core 수를 보수적으로 추정해 사용한다.
  `num_workers`와 함께 무제한 논리 core oversubscription을 만들지 않는다.
- LLM은 `gemini`, `openai`, `openrouter`, `ollama`를 공통 `LLMProviderAdapter` 경계로 제공한다.
- OpenAI와 OpenRouter는 관리형 애드온의 OpenAI SDK를 공유한다. 앱 패키지에서는 SDK를 제외하고
  애드온 worker에서만 로드한다. 각 provider는 고정 API 주소를 사용하며 API 키는 provider별
  환경변수나 별도의 OS 자격 증명에서 가져온다. OpenAI의 기본 모델은 `gpt-5.4-mini`다.
  노트 생성에는 JSON 모드가 필요하다. 첨부 PDF는 노트 작업당 한 번 보내 참고문으로 추출한다.
- Gemini API는 SDK의 요청별 retry를 명시적으로 설정한다. HTTP 500/502/503/504는 최초 요청 포함 최대 2회, 1~2초 backoff를 적용한다. 400/401/403/429는 자동 재시도하지 않는다. SDK가 지원하는 일시적 연결 오류도 같은 횟수 제한을 적용한다. 작업 전체를 다시 실행하지 않고 실패한 HTTP 요청만 재시도한다. 두 번 모두 실패하면 기존 오류로 종료한다.
- 녹음은 FFmpeg/AVFoundation 등 플랫폼 실행 세부사항을 `capture_runtime.py` 안에 둔다. 런타임은 앱에 포함된 `bin/ffmpeg`와 `bin/ffprobe`를 시스템 `PATH`보다 우선한다. 녹음 중 FFmpeg `astats`의 최신 peak dBFS를 서비스 경계로 제공하며 GUI는 이를 입력 레벨 미터로 표시한다.
- 외부 SDK import는 adapter/runtime 내부에서 지연 import할 수 있으며, 가벼운 명령과 테스트 import를 불필요하게 막지 않는다.
- provider 예외는 서비스/CLI가 처리할 수 있는 프로젝트 예외로 변환한다.

## C. 데이터와 보안

- 설정 일반값은 JSON config에 저장한다.
- STT/LLM API key는 `SecretStore`를 통해 OS credential store에 저장하며 `config.json`에 평문으로 기록하지 않는다.
- `LECTURE_AUTO_*`, `STT_*`, `LLM_*`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY` 환경변수는 명시된 설정 override 경로로만 사용한다.
- 사용자 workspace 경로는 `Path.expanduser().resolve()`를 거쳐 다룬다.
- 테스트에는 실제 API key, 강의 녹음, 개인 자료를 사용하지 않는다.

## D. STT/LLM 처리 규칙

STT 처리 순서는 기본적으로 다음과 같다.

```text
recording
  → (선택) volume/noise refinement
  → STT adapter
  → raw transcript
  → raw STT metadata sidecar
  → (선택) LLM refinement
  → edited transcript
```

local STT는 raw transcript와 별도로 `*-raw.stt.json` sidecar를 쓴다. schema version,
provider/language/runtime, segment 시작·종료, `avg_logprob`, `compression_ratio`,
`no_speech_prob`, temperature와 선택적 word probability/timestamp를 포함한다.
raw Markdown과 기존 CLI JSON의 기본 구조는 유지한다. `stt_quality.py`의
`ko-lecture-v1` 기준은 로컬 corpus의 false-positive를 줄이도록
`avg_logprob < -1.10`, `compression_ratio > 2.45`,
`no_speech_prob > 0.70`, 문자율 13자/초와 반복 탐지를 사용한다.

언어를 지정하지 않은 local 전사는 언어 감지에만 Silero VAD를 적용한다. 60초 단위로
오디오를 검사해 실제 음성을 최대 90초 모으고, 30초씩 최대 3회 감지한다. 확률 0.8
이상이면 채택하고 그렇지 않으면 다수결과 확률로 선택한다. 음성이 없으면 언어와 전사 구간을
비워 반환하고 `language_detection_source`에 `no_speech`를 기록한다. STT가 성공했지만
전사할 발화 텍스트가 없으면 raw Markdown에 `음성이 감지되지 않았습니다.`를 저장한다.
명시한 언어, 본 전사의 VAD 설정과 원본 timestamp는 유지하며, sidecar에 실제 감지
확률과 `language_detection_source`를 기록한다. 확률 0.8 미만의 자동 감지 언어는
재전사에 강제하지 않고 해당 구간의 VAD 적용 후 다시 감지한다.

선택적 재전사는 의심 구간 앞뒤 기본 1.5초를 합치고 최대 8구간·총 120초까지만
beam 5 또는 명시한 강한 모델로 한 번 재처리한다. 각 구간의 PCM 샘플을 잘라 전달해
VAD와 디코딩 범위를 제한하고 segment/word timestamp를 원본 시간축으로 복원한다.
결과는 timestamp midpoint로 묶되, 재전사가 비어 있거나 품질 경고가 있거나 구간을
벗어나면 원문을 유지한다. 모든 원문 segment에 겹치는 결과가 있어야 하며, 정규화한
문자 수가 원문의 절반 미만이면 누락 위험으로 거부한다. 길이 가중 confidence 점수가
개선된 구간만 교체하고 정렬·중복 제거한다. 이는 정확도의 보장이 아닌 보수적인
교체 기준이다. 의심 segment 또는 시간이 60% 이상이면
무한 재시도 대신 `full_model_upgrade_recommended`를 기록한다. progress/cancel은
1차 segment generator iteration과 2차 window iteration 양쪽에서 유지한다.

local 성능 설정은 config JSON과 `STT_*` 환경변수, CLI/TUI/GUI에서 동일하게 다룬다.
기존 config에 필드가 없으면 CPU/int8/batch 1/beam 5/VAD off라는 종전 동작을 유지한다.
`cpu-fast`, `cpu-balanced`, `nvidia-balanced`, `quality-retry` 예시는
`stt_profiles.py`와 benchmark CLI가 같은 정의를 사용한다. Apple Metal/Core ML/MLX,
OpenVINO, Vulkan/ROCm, SenseVoice, Qwen3-ASR, Moonshine은 별도 model format·cache·
runtime·license를 가진 optional benchmark로 관리하며 기본 provider로 자동 채택하지 않는다.
graphics corpus A/B에서 1차 VAD 최소 무음 1,000ms가 2,000ms보다 누락과 반복을
줄였으므로 fast/balanced profile은 1,000ms를 사용한다. 품질 재전사는 앞뒤 문맥과
beam 5를 쓰므로 보수적인 2,000ms를 유지한다.

오디오 preflight는 FFprobe와 FFmpeg `volumedetect`/`silencedetect`로 duration,
sample rate, channel, mean/peak volume, clipping 위험과 silence 비율을 측정한다.
결과는 VAD, loudness normalization, capture level 점검의 benchmark 후보만 제안하며
원본을 덮어쓰거나 denoise/normalization을 자동 강제하지 않는다.
재사용이 2회 이상인 경우만 checksum 기반 16 kHz mono FLAC canonical cache 후보를
만들 수 있다. `loudnorm`은 실제 저음량·비 clipping, 80 Hz high-pass는 저주파 진동,
DeepFilterNet은 지속 잡음이 확인된 경우에만 A/B 후보가 된다. raw/normalized/denoised
각각의 CER·용어 recall을 비교해 개선이 없으면 raw를 선택한다. `dynaudnorm`은 기본 off다.

세션 제목·과목의 고유명사, 영문 약어, 전문용어는 최대 64개·1,000자로 제한하고
중복 제거한 뒤 `hotwords`로 전달한다. PDF/PPTX 자료 용어는 Whisper 디코딩을
오염시키지 않도록 STT hotword에 자동 주입하지 않고, LLM 정제의 철자 검증 문맥으로만
사용하며 실제 발화의 증거로 취급하지 않는다.

LLM 정제는 각 chunk에 해당하는 ASR segment와 앞뒤 한 segment만 선택하고,
신뢰도(avg_logprob < -1.1) 또는 무음확률(no_speech_prob > 0.7) 경고가 있는 행을 먼저 선택한 뒤 최대 80개를 적용한다. 전사문과 연결되지 않는 segment, 전체 quality 보고서와
다른 시간대의 ASR 후보는 요청에 포함하지 않는다. segment 본문을 JSON에 복제하지
않고 chunk 기준 시작·끝 문자 위치, 시작 시간, confidence를 공통 field 목록과 배열로
전달한다. 시간·confidence는 LLM 입력에서만 소수 셋째 자리까지 줄이며 raw sidecar는
변경하지 않는다. 인접 원문은 chunk 앞뒤 각 240자까지만 제공하고 glossary는
1,000자로 제한한다. 현재 전사문·인접 문맥에 이미 있는 ASR 후보 원문은 재첨부하지
않고 다른 후보 표현만 남긴다.

노트 생성은 pypdf로 PDF 페이지별 텍스트와 전사문 구간의 용어를 비교해 관련도가 높은
페이지와 인접 페이지, 텍스트가 부족한 페이지를 선별한다. 매칭 근거가 부족하거나 로컬
분석에 실패하면 전체 PDF를 사용한다. 선별본은 임시 파일에 만들고 원본 페이지 번호를
모델에 전달하며 원본 자료는 수정하지 않는다. 관리형 hosted worker에서는 앱이 먼저 선별한다.
Gemini·OpenAI·OpenRouter는 선별 PDF 또는 전체 PDF를 한 번 읽어 강의 범위에 관련된
용어·수식·그림·코드·예제를 최대 8,000자의 페이지별 참고문으로 추출한다.
관련 참고문이 없으면 전사문으로 노트를 생성한다. Ollama 비전 모델은 선별 페이지를
QtPdf로 렌더링하며 텍스트 모델은 pypdf 텍스트를 사용한다. 스캔 PDF에 비전이 필요한
경우 오류로 안내한다.

PDF 내용과 전사문, provider/model/thinking 설정이 동일한 최근 한 건의 참고문은
adapter 수명 동안 전용 임시 디렉터리에 재사용한다. 성공한 참고문은 노트 생성 실패 이후에도
재사용할 수 있으며 입력이 달라지면 새로 추출한다. 모델에 전달한 원본 페이지 번호는
보완 내용의 출처 표시에 사용한다. 전사문에서 다룬 주제와 설명 깊이, 직접 지칭한
자료 요소를 기준으로 노트 범위를 결정하며 자료만의 추가 이론과 예제는 제외한다.

노트 미리보기는 SessionService 메모리에 최근 8개 세션까지 보관한다. 같은 세션의
전사문/source, PDF 내용·경로, 제목·과목, 템플릿, LLM 설정이 같으면 저장 시
미리보기 결과를 그대로 사용하고 저장 성공 후 제거한다. 미리보기 재요청은 다시
생성하며 입력 변경, 서비스 재생성, 앱 종료 시 재사용하지 않는다. 실패·취소된
생성 결과는 보관하지 않는다. 일반 저장의 기존 재생성 동작은 유지한다.

LLM 요청별 단계·호출 수·시간과 provider가 제공한 입력/출력/캐시/추론 토큰 수 및 비용은
`~/.lecture_auto/logs/llm-usage.jsonl`에 기록한다(1 MB, 백업 2개).
전사문, 자료 내용, API key는 기록하지 않으며 사용량 필드 누락이나 로그 저장 실패는
생성 작업을 중단하지 않는다. 로그의 requests는 완료된 SDK 호출 수이며 내부 HTTP
재시도 횟수나 실패 응답의 토큰 사용량을 나타내지 않는다. 정제 요청은 본문·보조 문맥·system instruction의
문자 수도 분리해서 기록한다. 노트 내용 검토는 `note_audit` 단계로 기록한다.
Gemini 정제와 노트 요청은 API가 제공한 종료 사유(`finish_reason`)도 기록한다.
노트 생성 요청은 prompt와 system instruction 문자 수를 기록한다.

LLM refine는 raw sidecar의 timestamp, confidence, 1차/2차 ASR 정보를 선택적 evidence로
받는다. 문장부호·띄어쓰기·문장 경계·무의미 반복뿐 아니라 강의 주제와 인접 문장으로
의도가 분명한 발음 유사 ASR 오인식과 깨진 표현도 교정한다. confidence가 낮다는 이유만으로
오인식을 그대로 두지 않되, 근거 없는 누락 문장·사실·숫자·수식·고유명사는 생성하지 않는다.
문맥과 ASR 후보를 사용한 뒤에도 여러 해석이 남을 때만 `[불명확 mm:ss]`로 보존한다.
문장 경계 chunking을 사용하며 결과 옆 audit JSON에 checksum, 숫자/고유명사 변경과
unified diff를 기록한다.

benchmark 결과는 CER/WER, 용어 recall, 숫자·수식 recall, 누락률, 무음 hallucination,
반복, RTF, cold/warm wall time, worker peak RAM과 가능한 경우 NVIDIA VRAM,
모델/runtime/hardware/options/version을 기록한다. `--refined-dir`가 있으면 refine 전후
지표와 새 숫자·고유명사 변경도 분리해 계산한다. 개인 corpus 없는 CI는 합성/mock만 쓴다.

노트 생성은 edited transcript를 우선하고 없으면 raw transcript를 사용한다. 결과 포맷은 항상 `structured-notes`다.
최상위 Markdown 제목은 고정 문구가 아니라 transcript의 중심 주제를 요약한 `note_title`로 생성한다.
provider가 제목을 누락하거나 일반적인 제목을 반환하면 첫 번째 topic overview 항목을 호환 fallback으로 사용한다.

Gemini, OpenAI, OpenRouter, Ollama 노트 생성은 같은 흐름을 따르고 앱이 최종 Markdown을 렌더링한다.

```text
transcript → 긴 경우 문장 경계로 분할하고 번호별 근거 추출
  → 주제별 JSON 초안
  → 내용 검토 → 필요 시 관련 원문으로 문제 섹션 1회 보완 후 재검토
  → Markdown 렌더링
```

Hosted 노트의 기본 chunk는 기존 최대 10,000자 범위에서 최소 8,000자까지 확대한다
(더 작은 사용자 지정 크기와 Ollama의 기존 크기는 유지한다). 정제 chunk는 별도 기존 규칙을 따른다.
Gemini는 자료 추출과 조각 분석에서 medium/high를 low로 낮추며, 검토는 high를 medium으로
제한한다. 최종 노트와 내용 보완에는 사용자 추론 설정을 사용한다.
긴 전사는 조각별 앞뒤 최대 240자의 보조 문맥을 사용한다. 조각에서 정의·조건·작동 단계·
수식·코드·예제의 입력과 결과를 추출한 뒤 주제별로 정리한다. 짧은 전사는 원문에서
바로 초안을 만든다. 본문에는 입력, 동작, 이유와 조건을 원문이 뒷받침하는 깊이까지
설명하고 예제 풀이를 관련 주제에 배치한다. 독립 수식과 코드는 블록으로 렌더링한다.
검토는 놓친 인과관계·단계·결과, 근거 없는 주장과 본문으로 풀 수 없는 복습 질문을
확인한다. 자료가 있으면 조각별 관련 참고문을 전달하며 전사문 내 실제 인용 근거를
검증하고 근거가 잘못된 조각은 원문을 사용한다. 병합은 추출 근거를 재사용하며 원문
fallback이 있을 때만 관련 참고문을 추가한다. 자료 첨부 시 검토는 전사문 원문과 참고문을
대조해 강의 범위 밖 내용도 찾아 제거한다. 보완은 문제 섹션과 관련 원문을 사용하고
수정 섹션 및 관련 섹션을 재검토한다. 명시적으로 범위 밖이라고 확인된 내용의 제거를
검증할 수 없으면 `NOTE_QUALITY_FAILED`로 종료한다.
JSON 문자열의 정상 이스케이프 쌍을 유지하면서 잘못된 백슬래시를 보정한다.
줄바꿈이나 탭과 충돌하는 LaTeX 명령의 보정은 달러 기호로 구분된 수식에 적용한다.
그래도 JSON을 읽을 수 없으면 해당 요청만 한 번 복구하고, 빈 응답이면 같은 요청을 다시 보낸다.
전사 조각의 JSON을 끝내 읽을 수 없으면 해당 조각의 원문을 병합에 사용한다.
자료 없는 노트의 잘못된 검토 응답과 항목은 건너뛴다. 자료 첨부 시 검토를 완료할 수
없으면 기존 노트를 보존한다. 일반 보완에서 비워진 섹션은 기존 내용을 유지하고 범위
밖으로 확인된 항목은 빈 배열로 제거할 수 있다.
일부 섹션이 누락돼도 생성된 내용이 있으면 노트를 반환한다. 내용이 전혀 없거나
초안의 JSON을 끝내 읽을 수 없으면 `NOTE_QUALITY_FAILED`를 반환해 기존 노트를 보존한다.

이 규칙을 바꾸면 `llm_adapter.py`, 관련 테스트, `src/lecture_auto/templates/structured-notes.md`, 사용자 문서를 함께 검토한다.

## E. 공개 인터페이스 호환성

- 기존 CLI 명령 이름과 주요 인자(`session`, `capture`, `transcription`, `summarize`, `library`, `config`)를 유지한다.
- 대부분의 명령은 사람이 읽는 기본 출력과 `--json` 출력을 제공한다.
- JSON 결과는 `command`, `payload`, `message` 구조를 기본으로 하며, 변경 시 출력 테스트를 먼저 갱신한다.
- 세션 상태와 workspace 파일명 규칙은 기존 데이터가 계속 열리도록 하위 호환성을 우선한다.

## F. 검증

```bash
pytest -q
python scripts/verify_lightweight_app.py --app <standalone-dir> --report <nuitka-report.xml>
lecture-auto --help
```

변경 범위가 작으면 관련 테스트를 먼저 실행하고, 최종적으로 전체 테스트를 실행한다. 실제 provider/장치가 필요한 검증은 통합 환경에서만 수행하고 기본 테스트를 외부 서비스에 의존시키지 않는다.

정제는 선택한 전사문 옆 `*.refine-checkpoint.json`에 성공한 구간을 atomic replace로 저장한다.
원문·chunk 경계·evidence·system instruction·LLM 설정의 SHA-256이 같은 경우에만 재사용한다.
설정의 API key는 해시 입력으로만 사용하며 파일에 저장하지 않는다. 실패·취소 시 완료한
구간을 유지하고 최종 전사문과 audit 저장 성공 후 checkpoint를 삭제한다. 비어 있거나
손상된 checkpoint는 재사용하지 않는다. Gemini add-on에도 선택적 checkpoint_path를 전달한다.
정제 구간 전체가 동일한 어절 16회 이상으로만 구성되면 마지막 문장부호를 제외하고
문자만 있는 경우에 한해 원래 어절을 문장부호와 함께 한 번 보존한다. 이 경우 모델을 호출하지
않고 같은 checkpoint에 저장한다. 다른 구간에서 모델 응답이 비면 해당 구간 번호와 함께
실패하고 이전까지 완료한 구간만 유지한다.
정제 지시문은 보존·교정·불확실성 규칙을 유지하면서 압축한다.
