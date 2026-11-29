TendonHand
A five-finger, forearm-actuated tendon-driven robotic hand for reproducible grasping and tendon transmission experiments.

Status: Planning / pre-MVP. No performance results have been validated yet.
Overview
전완부에 모터를 집중 배치하고 와이어를 통해 다섯 손가락을 구동하는 로봇핸드를 개발한다. 손 부분의 질량과 관성을 줄이는 설계 가설을 검토하고, 와이어 마찰·유격·탄성에 따른 관절 추종 오차를 측정한다.
MVP — 2026-12-20 (KST)
- 5지 손 및 전완부 구동기 프레임 제작
- 손가락별 독립 굽힘 명령(5개 구동 채널), 수동 복귀 방식 우선
- STM32 기반 PWM 및 PC 명령 인터페이스
- 단일 손가락의 관절각 및 와이어 장력 계측, 저하중 반복 실험
- 가벼운 물체 파지 시연, CAD/BOM/펌웨어/실험 데이터 및 재현 절차 공개
5개 구동 채널은 모든 손가락 관절의 독립 제어를 의미하지 않는다. 초기 엄지 대립각은 고정한다. 손목 구동, 능동 신전, 촉각 배열, 정밀 힘 제어 및 전체 논문 재현은 MVP 이후로 미룬다.
Proposed architecture
PC (Python / serial) → STM32G474RE → PWM → forearm servos → spools / tendons → fingers

Joint angle and tendon tension sensors → MCU / data acquisition → CSV logging → offline identification and evaluation.

Existing MG90S servos are candidates for low-load prototyping only; usable torque, travel, power supply and thermal limits must be verified. Mechanical design, sensor selection and power budget remain open.
Research direction
Question: Can joint feedback and tendon friction compensation improve tracking accuracy and repeatability compared with motor-command-only control?
1. Derive spool displacement and tendon moment-arm relationships; document assumptions.
2. Identify friction, slack and hysteresis using a single-finger testbed.
3. Compare motor-command-only baseline with joint-feedback control; add friction compensation after identification.
4. Evaluate angular RMSE, repeatability, tension transmission, grasp success and failure cases. Report conditions, raw data and uncertainty; do not assume improvement.
Reading / reproduction targets
- Design and Control of a Tendon-Driven Robotic Finger Based on Grasping Task Analysis: tendon routing and finger experiment; first reading target.
- Friction Estimation for Tendon-Driven Robotic Hands: friction identification; post-MVP full reproduction target.
- BRL/Pisa/IIT SoftHand: design reference, not an identical actuation architecture.
Read original methods and record parameters before claiming reproduction. These are reference candidates, not completed reproductions.
Team workflow
Proposed split (confirm together): mechanical lead — CAD, routing, printing and assembly; controls lead — modelling, firmware, sensing and experiments. Both review interfaces and integration. Record individual contributions through commits and test logs.
Safety
Use a guarded, low-load bench; keep hands clear of pinch points. Use mechanical stops, rated external power, common ground, appropriate current protection and a physical power cutoff. Verify safe startup and fault behavior before integration. No human-contact tests in MVP.
Roadmap
See [TODO.md](TODO.md) for dated tasks, dependencies and acceptance criteria. Only documentation is present at initialization. Public release of code/CAD/data requires agreement on attribution and licensing; no license has been selected yet.





References
- Paper 01. Design and Control of a Tendon-Driven Robotic Finger Based on Grasping Task Analysis (2024)
- Paper 02. Friction Estimation for Tendon-Driven Robotic Hands (2021)
- Paper 03. BRL/Pisa/IIT SoftHand: A Low-Cost, 3D-Printed, Underactuated, Tendon-Driven Hand (2022)
- Paper 04. Friction Compensation Techniques for Tendon-Driven Robotic Hands
- Paper 05. Tactile SoftHand-A (2025)
