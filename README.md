# GPT from Scratch

PyTorch를 활용하여 GPT(Generative Pre-trained Transformer)를 직접 구현하고, 대규모 언어 모델(LLM)의 동작 원리를 이해하기 위한 학습 프로젝트입니다.

## 프로젝트 목표

- 자연어가 토큰과 벡터로 표현되는 과정 이해
- Self-Attention의 수학적 원리 및 구조 이해
- Transformer Decoder 기반 언어 모델 직접 구현
- Next Token Prediction을 통한 언어 모델 학습
- 다양한 Sampling 기법에 따른 텍스트 생성 결과 비교

## 구현 원칙

- PyTorch의 기본 연산과 신경망 모듈을 활용합니다.
- `nn.Transformer`, `nn.MultiheadAttention` 등의 고수준 모듈에 의존하지 않고 핵심 연산을 직접 구현합니다.
- 각 구성 요소의 동작을 검증한 후 전체 모델로 통합합니다.

## 학습 및 구현 로드맵

| 구성 요소 | 이론 학습 | 구현 |
|---|:---:|:---:|
| Tokenizer | ✅ | ⬜ |
| Token Embedding | ✅ | ⬜ |
| Positional Encoding | ⬜ | ⬜ |
| Self-Attention | ⬜ | ⬜ |
| Causal Masking | ⬜ | ⬜ |
| Multi-Head Attention | ⬜ | ⬜ |
| Feed Forward Network | ⬜ | ⬜ |
| Layer Normalization | ⬜ | ⬜ |
| Residual Connection | ⬜ | ⬜ |
| Transformer Block | ⬜ | ⬜ |
| GPT Architecture | ⬜ | ⬜ |
| Next Token Prediction | ⬜ | ⬜ |
| Sampling | ⬜ | ⬜ |

## 개발 환경

- Python
- PyTorch
- NVIDIA GeForce RTX 3070
