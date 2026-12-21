# 2D → 3D 변환기

이미지나 설명을 받아 3D 모델(STL / OBJ / GLB)로 만드는 웹앱입니다.

1. **분석**: 이미지와 요청을 LLM이 분석해 제작 계획(대상, 포즈, 높이 mm, 포맷)을 정리합니다. 채팅으로 수정할 수 있습니다.
2. **이미지 생성**: 원본과 다른 포즈가 필요하거나 이미지 없이 설명만 있으면, 3D 변환용 이미지(정면 전신, 흰 배경)를 새로 만듭니다. 확인 후 다시 생성할 수 있습니다.
3. **3D 생성**: 배경 제거(rembg) → Meshy / Tripo3D / TripoSR → 높이를 mm로 맞춰 내보냅니다.
4. **결과**: 브라우저에서 3D 미리보기, 파일 다운로드.

| 선택 | 분석 LLM | 이미지 생성 |
|---|---|---|
| Gemini | Gemini (`GEMINI_TEXT_MODEL`) | Nano Banana (`GEMINI_IMAGE_MODEL`) |
| OpenAI | `OPENAI_TEXT_MODEL` | `OPENAI_IMAGE_MODEL` |
| 로컬 | Ollama 비전 모델 | Stable Diffusion 1.5 (diffusers) |

3D 엔진: Meshy(API), Tripo3D(API), TripoSR(로컬).

## 설치 / 실행

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
copy .env.example .env      # 사용할 서비스의 API 키 입력
.\.venv\Scripts\python -m uvicorn backend.main:app --port 8000
```

브라우저에서 http://localhost:8000 을 엽니다. 처음 3D 생성 시 rembg 모델(약 170MB)을 내려받습니다.

## 로컬 모드 (선택, 실험적)

GTX 1060 3GB처럼 VRAM이 작으면 느리거나 메모리가 부족할 수 있습니다. TripoSR은 GPU 메모리가 부족하면 CPU로 다시 시도합니다(수 분 소요).

torch와 TripoSR 때문에 Python 3.11 환경을 따로 쓰는 것을 권장합니다.

```powershell
conda create -n minipjt311 python=3.11 -y
conda activate minipjt311
pip install -r requirements.txt
pip install torch --index-url https://download.pytorch.org/whl/cu121
pip install diffusers transformers accelerate
git clone https://github.com/VAST-AI-Research/TripoSR vendor/TripoSR
pip install -r vendor/TripoSR/requirements.txt   # torchmcubes 빌드에 C++ 빌드 도구 필요
python -m uvicorn backend.main:app --port 8000
```

Ollama: https://ollama.com 에서 설치 후 `ollama pull qwen2.5vl:3b`.

`.env`의 `TRIPOSR_MC_RESOLUTION`(기본 128)과 `TRIPOSR_CHUNK`(기본 4096)를 낮추면 메모리를 덜 씁니다.

## 출력 규칙

- 높이(mm)는 모델의 세로(Y) 길이 기준이고, 바닥이 0에 오도록 맞춥니다.
- STL은 슬라이서 관례대로 Z-up, OBJ/GLB는 Y-up입니다.
- 결과 화면에 닫힌 메쉬(watertight) 여부가 표시됩니다. 열린 메쉬는 슬라이서에서 복구가 필요할 수 있습니다.

## 참고

- Meshy는 v1 API를 사용합니다. v1은 2027-03-15에 종료 예정이라 그 전에 v2로 바꿔야 합니다.
- 모델 ID는 `.env`에서 바꿀 수 있습니다. 서비스가 모델 이름을 바꾸면 여기만 고치면 됩니다.
- 작업 상태는 메모리에만 있어서 서버를 다시 켜면 사라집니다. 생성 파일은 `data/`에 남습니다.

## 구조

```
backend/main.py          API 라우트, 정적 파일 서빙
backend/spec.py          제작 사양 모델, 분석 프롬프트
backend/jobs.py          백그라운드 작업 + 상태
backend/postprocess.py   배경 제거, 크기 조정, STL/OBJ/GLB 내보내기
backend/providers/       llm.py, imagegen.py, mesh3d.py (제공사별 함수)
frontend/                index.html, app.js(three.js 뷰어), style.css
```
