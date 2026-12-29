# Lecture Auto

[English documentation](../README.md)

컴퓨터가 수업을 대신 듣게 해주는 데스크톱 GUI, CLI, TUI 애플리케이션.

녹음한 강의 오디오를 전사하고, 전사문을 다듬고, 구조화된 강의 노트까지 자동으로 만든다. 수업을 사람이 실시간으로 정리하는 대신, 프로그램이 `recording -> transcript -> structured notes` 흐름을 맡는다.

## What It Does

- 강의 세션 생성/관리
- 마이크 또는 시스템 오디오 녹음
- STT로 전사문 생성
- LLM으로 전사문 refinement
- LLM으로 구조화 노트 생성
- PDF/PPT/PPTX 수업 자료를 세션에 첨부
- 생성된 노트, 전사문, 녹음 파일 검색/열기
- 데스크톱 GUI, CLI 명령, 대화형 TUI 지원

노트는 `structured-notes` 형식으로 생성된다. 핵심 주제의 작동 단계와 조건을 설명하고, 전사문에 있는 예제는 풀이와 함께 담는다. 강의에서 다룬 내용을 기준으로 관련 PDF 페이지를 선별해 용어·수식·그림을 보완하고 가능한 경우 페이지를 표시한다. 앱은 빠진 설명, 강의 범위를 벗어난 내용과 복습 질문을 검토한 뒤 JSON을 Markdown으로 렌더링한다. 같은 입력의 최근 참고문은 앱 실행 중 재사용해 반복 처리 비용을 줄인다.

## How to Install

설치와 provider 설정 세부 내용은 [setup.ko.md](setup.ko.md)를 참고한다. 영문 설치 문서는 [setup.md](setup.md)에서 볼 수 있다.

### Windows/Linux 앱 다운로드

[최신 GitHub Release](https://github.com/fullsack73/lecture-auto/releases/latest)에서 미리 빌드된 64비트 패키지를 받을 수 있다.

- Windows 설치 파일: `LectureAuto-Setup.exe`
- Linux AppImage: `LectureAuto-linux-x86_64.AppImage`
- Linux portable archive: `LectureAuto-linux-x86_64.tar.gz`

FFmpeg와 FFprobe가 포함되어 있다. 코드 서명이 없어 Windows에서 SmartScreen 경고가 표시될 수 있다. `SHA256SUMS.txt`에서 SHA-256 값을 확인할 수 있다.

macOS와 로컬 개발 빌드는 아래 소스 빌드 절차를 사용한다.

먼저 저장소를 clone한다.

```bash
git clone https://github.com/fullsack73/lecture-auto.git
cd lecture-auto
```

### 1. 데스크톱 앱 로컬 빌드 및 실행

빌드 전에 Python 3.11 이상과 Rust toolchain을 설치한다. 데스크톱 앱은 교차 컴파일하지 않고 실행할 운영체제에서 네이티브로 빌드한다.

#### macOS (Apple Silicon)

Xcode Command Line Tools와 ARM64 Python 3.11을 설치한다. 녹음과 작업을 보호하기 위해 빌드 또는 설치 전에 Lecture Auto를 종료한다. 그다음 앱을 빌드하고 설치한다.

```bash
xcode-select --install  # Command Line Tools가 이미 있으면 생략
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[build]'
PYTHON=.venv/bin/python UV=.venv/bin/uv scripts/build_macos_app.sh --install
open "/Applications/Lecture Auto.app"
```

`.venv`에 빌드 의존성이 이미 설치돼 있다면 마지막 빌드 명령만 실행하면 된다. 다른 가상환경이 활성화돼 있더라도 이 환경을 사용하도록 경로를 명시한다. 설치하지 않고 빌드만 하려면 `--install`을 빼면 된다. 결과는 `build/macos/Lecture Auto.app`에 생성된다.

빌드는 ARM64 FFmpeg/FFprobe를 앱에 포함하고 로컬 실행용 ad-hoc 서명을 적용한다. Developer ID 서명이나 Apple 공증을 거친 공개 배포본은 아니다. 요구사항과 문제 해결은 [macOS 빌드 가이드](setup.ko.md#macos-데스크톱-앱-로컬-빌드)를 참고한다.

#### Windows (x86_64)

PowerShell에서 빌드 환경을 만들고 네이티브 빌드를 실행한다.

```powershell
python -m venv .venv
./.venv/Scripts/Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[build]"
./scripts/build_windows_app.ps1
./build/windows/LectureAuto.dist/LectureAuto.exe
```

Inno Setup 6가 설치되어 있으면 `-Installer`를 추가해 `dist-installer/LectureAuto-Setup.exe`도 만들 수 있다. 네이티브 컴파일러 요구사항은 [Windows 빌드 가이드](setup.ko.md#windows-데스크톱-앱-로컬-빌드)를 참고한다.

#### Linux (x86_64 또는 ARM64)

[Linux 빌드 가이드](setup.ko.md#linux-데스크톱-앱-로컬-빌드)에 나온 compiler, `patchelf`, 배포판 패키지를 설치한 뒤 실행한다.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[build]'
bash scripts/build_linux_app.sh
build/linux/LectureAuto.dist/LectureAuto
```

`--appimage`를 지정하면 portable tar archive와 함께 AppImage도 만든다. Windows/Linux 빌드는 checksum으로 검증한 LGPL FFmpeg/FFprobe와 라이선스 고지를 포함한다.

PySide6 데스크톱 앱은 CLI/TUI와 같은 workspace와 세션 데이터를 사용한다. 세션 관리, 녹음, 자료 import, 오디오 정제, 전사, 전사문 정제, 노트 생성, library 검색, 안전한 API key 저장, 로컬 모델 관리를 지원한다.

### 2. CLI/TUI 설치 및 사용

source checkout에서 설치하기 전에 Python 3.11 이상, FFmpeg, Rust를 설치한다. 일부 Python dependency가 native extension을 빌드하면서 Rust toolchain을 요구한다. Rust는 [rustup.rs](https://rustup.rs/)에서 설치하고, `cargo`가 `PATH`에서 잡히도록 터미널을 다시 연다.

```bash
python -m pip install -e .
```

workspace와 provider를 설정한다.

```bash
lecture-auto config set \
  --workspace ./lecture_data \
  --stt-language korean \
  --llm-language korean \
  --stt-mode api \
  --stt-api-provider deepgram \
  --stt-api-key "your-stt-key" \
  --gemini-api-key "your-google-api-key"
```

대화형 TUI를 연다.

```bash
lecture-auto
```

CLI로 전체 세션을 처리한다.

```bash
lecture-auto session create \
  --session-id week-01 \
  --date 2026-05-08 \
  --title "Intro Lecture" \
  --course CS101

lecture-auto capture start week-01
lecture-auto capture stop week-01
lecture-auto transcription run week-01
lecture-auto summarize --id week-01
```

결과물은 workspace 아래에 저장된다.

```text
metadata/sessions.json
recordings/[course/]session-id.wav
transcripts/[course/]session-id-raw.md
transcripts/[course/]session-id-edited.md
materials/[course/]session-id.pdf
notes/[course/]session-id.md
```

## Main Workflow

1. 세션 생성
2. 수업 녹음
3. STT 실행
4. 전사문 refine
5. 노트 생성
6. library에서 결과 확인

전사문 refine는 현재 TUI의 Transcription 메뉴에서 실행한다. 노트 생성은 가장 좋은 전사문을 사용한다. edited transcript가 있으면 raw transcript보다 우선한다.

## Commands

### TUI

```bash
lecture-auto
```

가장 편한 진입점. 세션, 녹음, 전사, 전사문 refine, 노트 생성, library, 설정을 메뉴로 조작한다.

### Config

```bash
lecture-auto config set [OPTIONS]
lecture-auto config show
```

자주 쓰는 옵션:

```bash
lecture-auto config set --workspace ./lecture_data
lecture-auto config set --stt-language korean --llm-language korean
lecture-auto config set --stt-mode api --stt-api-provider deepgram --stt-api-key "..."
lecture-auto config set --gemini-api-key "..." --llm-model gemma-4-26b-a4b-it
```

### Session

```bash
lecture-auto session create --session-id <id> --date <YYYY-MM-DD> [--title <title>] [--course <course>]
lecture-auto session history
lecture-auto session detail <session_id>
lecture-auto session update <session_id> [OPTIONS]
lecture-auto session delete <session_id>
lecture-auto session import-material <session_id> <material_path>
lecture-auto session refine-audio <session_id>
lecture-auto session refine-noise <session_id>
```

`import-material`는 PDF, PPT, PPTX를 받는다. PPT/PPTX는 PDF로 변환해 세션 자료로 저장한다.

### Capture

```bash
lecture-auto capture start <session_id>
lecture-auto capture stop <session_id>
```

녹음은 macOS에서 FFmpeg/AVFoundation, Windows에서 DirectShow, Linux에서 PulseAudio 또는 ALSA를 사용한다. 시스템 오디오 녹음에는 loopback 또는 monitor 장치가 필요할 수 있다.

### Transcription

```bash
lecture-auto transcription run <session_id>
```

설정된 STT provider로 녹음 파일을 전사한다. refined audio가 있으면 refined audio를 우선 사용한다.

### Summarize

```bash
lecture-auto summarize --id <session_id>
lecture-auto summarize --id <session_id> --preview
```

전사문에서 내용 기반 제목을 가진 구조화 강의 노트를 만든다. 템플릿 선택은 deprecated이며, 항상 `structured-notes` 형식을 사용한다.

### Library

```bash
lecture-auto library list
lecture-auto library search <query>
lecture-auto library open <session_id>
lecture-auto library open <session_id> --transcript
lecture-auto library open <session_id> --recordings
```

저장된 세션과 생성물 탐색용.

## Providers

STT:

- `api`: Deepgram 또는 OpenAI-compatible provider
- `local`: local Whisper/faster-whisper
- local mode는 device/compute/batch/VAD/beam/hotwords와 제한된 저신뢰 구간 재전사를 CLI·TUI·GUI에서 설정
- raw Markdown 옆 `*-raw.stt.json`에 timestamp/confidence/runtime을 보존
- 장수 worker가 같은 모델을 재사용하고 idle/unload/취소/비정상 종료 시 정리
- GUI의 전사와 LLM 작업은 각각 독립된 대기열에서 요청 순서대로 처리하며 동시에 실행 가능
- 녹음 시작/중지·오디오 가져오기·볼륨 보정·노이즈 제거는 AI 대기열과 별도로 실행
- 작업 취소는 대기 중 요청도 취소하며, 개별 작업 실패 후 다음 요청은 계속 실행. 대기열은 앱을 종료하면 사라짐
- edited transcript 옆 `*.audit.json`에 숫자·고유명사 변경과 diff를 보존

### 로컬 STT 하드웨어별 추천

아래 값은 **추천값이며 자동 적용되지 않는다**. benchmark의 같은 이름 profile로
재현할 수 있고, 앱에서는 각 값을 명시한다.

| 하드웨어 | 모델 | device / compute | 용도 |
| --- | --- | --- | --- |
| 저사양 CPU, RAM 8GB 이하 | `base` | `cpu / int8` | 빠른 초안; 반복 검출 필수 |
| 일반 CPU, Apple Silicon | `small` | `cpu / int8` | 현재 기본 권장 |
| NVIDIA VRAM 4~6GB | `small` | `cuda / int8_float16` | GPU 저메모리 |
| NVIDIA VRAM 8~12GB | `medium` | `cuda / float16` | 속도·정확도 균형 |
| NVIDIA VRAM 16GB 이상 | `large-v3` | `cuda / float16` | 정확도 우선 |
| AMD/Intel GPU | `small` | `cpu / int8` | 현재 GPU backend 미지원 |

Apple Silicon의 Metal/Core ML/MLX와 AMD/Intel의 Vulkan/OpenVINO는 optional
benchmark 후보다. 별도 native runtime·모델 cache·배포물이 필요해 기본 패키지에는
포함하지 않는다. CUDA도 호환 cuBLAS/cuDNN이 설치되어야 한다.

LLM:

- `gemini`: Google API. hosted Gemini와 Gemma 4 model 지원
- `openai`: OpenAI API로 전사문 정제 및 구조화 노트 생성
- `openrouter`: OpenRouter API로 전사문 정제 및 노트 생성
- `ollama`: Ollama server. 노트 생성은 JSON harness를 거쳐 structured Markdown으로 렌더링

데스크톱 **설정 → 로컬 처리 환경**에서 **OpenAI / OpenRouter SDK**를 설치한다. LLM provider로 **OpenAI**를 선택하고 OpenAI API 키를 입력한다. 기본 모델은 `gpt-5.4-mini`다. 노트 생성에는 JSON 모드가 필요하고 PDF를 첨부하려면 텍스트와 이미지 입력을 지원하는 모델을 선택한다. 전사문과 첨부 PDF는 OpenAI로 전송된다. [OpenAI API 키 발급](https://platform.openai.com/api-keys)

CLI에서 OpenAI를 사용하려면 환경변수 `OPENAI_API_KEY`를 설정한 뒤 아래 명령을 실행한다.

```bash
lecture-auto runtime install --feature openai
lecture-auto config set --llm-provider openai
```

OpenRouter를 사용하려면 같은 SDK를 설치하고 LLM provider에 **OpenRouter**를 선택한 뒤 별도의 API 키와 모델 ID를 입력한다. 기본 모델 ID는 `openrouter/auto`다. 노트 생성에는 JSON 모드를 지원하는 모델이 필요하다. 전사문과 첨부 PDF는 OpenRouter로 전송된다. PDF 파싱과 모델 호출에 요금이 발생할 수 있다. Ollama는 비전 모델에 PDF 페이지를 이미지로 전달하고, 텍스트 모델에는 PDF에서 추출한 텍스트를 전달한다. Ollama에서 스캔 PDF를 쓰려면 비전 모델이 필요하다. [OpenRouter API 키 발급](https://openrouter.ai/keys)

CLI에서는 환경변수 `OPENROUTER_API_KEY`를 설정한 뒤 아래 명령을 실행한다.

```bash
lecture-auto runtime install --feature openrouter
lecture-auto config set --llm-provider openrouter --llm-model openrouter/auto
```

Google API 예시:

```bash
LLM_PROVIDER=gemini LLM_MODEL=gemma-4-26b-a4b-it lecture-auto summarize --id week-01
```

Ollama 예시:

```bash
LLM_PROVIDER=ollama LLM_MODEL=gemma4:31b-cloud lecture-auto summarize --id week-01
```

## Useful Environment Variables

```text
LECTURE_AUTO_WORKSPACE
LECTURE_AUTO_CAPTURE_SOURCE
LECTURE_AUTO_AUDIO_FORMAT
STT_MODE
STT_API_PROVIDER
STT_API_KEY
STT_LOCAL_MODEL
STT_LOCAL_DEVICE
STT_COMPUTE_TYPE
STT_BATCH_SIZE
STT_BEAM_SIZE
STT_TEMPERATURE
STT_VAD_FILTER
STT_VAD_MIN_SILENCE_MS
STT_CONDITION_ON_PREVIOUS_TEXT
STT_QUALITY_RETRY
STT_QUALITY_RETRY_MODEL
STT_QUALITY_RETRY_BEAM_SIZE
STT_QUALITY_RETRY_CONTEXT_SECONDS
STT_QUALITY_RETRY_MAX_WINDOWS
STT_QUALITY_RETRY_MAX_SECONDS
LECTURE_AUTO_WARM_WORKER_IDLE_SECONDS
STT_WORD_TIMESTAMPS
STT_HOTWORDS
STT_CPU_THREADS
STT_NUM_WORKERS
USE_DYNAUDNORM
LLM_PROVIDER
LLM_MODEL
LLM_THINKING_LEVEL
GEMINI_API_KEY
OPENAI_API_KEY
OPENROUTER_API_KEY
```

## JSON Output

대부분의 명령은 `--json`을 지원한다.

```bash
lecture-auto session detail week-01 --json
```

응답 형식:

```json
{"command":"session detail","payload":{},"message":"Loaded details for session 'week-01'."}
```

## Notes

- `lecture-auto`만 실행하면 TUI가 열린다.
- CLI는 반복 작업/스크립팅에 좋고, TUI는 세션별 작업에 편하다.
- 상세 설치, provider별 설정, 문제 해결은 [setup.ko.md](setup.ko.md)에 둔다.

### LLM 입력 사용량

전사문 정제는 해당 구간의 ASR 정보만 전달한다. Gemini 노트 생성은 첨부 PDF를
한 번 읽어 최대 8,000자의 참고문으로 재사용하므로 자료의 세부 내용이 압축될 수 있다.
미리보기 후 입력과 설정이 같으면 노트 저장은 추가 LLM 생성 없이 결과를 저장한다.
앱을 재시작하거나 설정을 다시 적용하면 미리보기를 다시 생성해야 한다.
사용량은 `~/.lecture_auto/logs/llm-usage.jsonl`에서 확인할 수 있다.
provider가 제공하는 토큰 수만 기록하며 강의 내용이나 API key는 남기지 않는다.

정제 중 실패하거나 취소했다면 같은 세션에서 다시 정제를 실행해 완료한 구간을 재사용할 수 있다.
본문·ASR 근거·모델·언어 등 요청 입력이 달라지면 처음부터 처리한다. 중간 결과는
전사문 옆 `*.refine-checkpoint.json`에 보관하고 최종 전사문과 audit 저장 성공 후 제거한다.
