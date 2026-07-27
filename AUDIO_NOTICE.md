# 효과음 고지

이 게임의 효과음 7종은 외부 샘플이나 음원 라이브러리를 쓰지 않고
`tools/generate_sfx.py`가 파형을 직접 합성해 만든 자체 제작물이다.

- `attack_warning.wav`
- `perfect_guard.wav`
- `player_hit.wav`
- `player_attack.wav`
- `guard_break.wav`
- `emergency_response.wav`
- `clock_warning.wav`

샘플링한 녹음물이 포함되어 있지 않으므로 제3자 오디오 라이선스 고지 의무가 없다.
재생성은 프로젝트 루트에서 `python3 tools/generate_sfx.py`로 한다.
