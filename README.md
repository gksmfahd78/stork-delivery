# Stork Delivery · 황새에게 길을 알려 주는 코딩 게임

**2020 제6회 하이톤 대상(게임 부문 1위)** · 2020.01.18–19 · Unity · C#

새해 첫날, 황새가 배달하던 아기를 잃어버렸습니다. 대회 주제인 ‘복덩이’를 아기로 풀어내고, 황새가 아기를 찾을 수 있도록 플레이어가 길과 행동 규칙을 함께 만드는 블록 코딩 게임을 개발했습니다.

<img src="https://github.com/gksmfahd78/stork-delivery/blob/master/Public/img/gam2.png" width="720" alt="발판 위의 황새와 화면 아래에서 골라 배치할 수 있는 블록과 표지판">

## 황새에게 점프를 가르치려면

1. 화면 아래에서 발판을 끌어다 놓아 황새가 지나갈 길을 만듭니다.
2. `Tab`으로 편집기를 열고 같은 줄에 **‘1m쯤 앞에 낭떠러지가 있으면’** 조건과 **‘점프한다’** 행동을 놓습니다.
3. 황새를 출발시켜 어디서 뛰고 어디에 착지하는지 확인합니다. 간격이 맞지 않으면 발판을 옮기거나 점프 강도를 바꿔 다시 시도합니다.

## 블록 한 줄이 움직임이 되기까지

저는 팀에서 [황새의 이동](Assets/Donghyun/Script/MoveAi.cs)을 맡았습니다. [2018년 인디게임 위크엔드에서 다룬 이동 규칙](https://github.com/gksmfahd78/unity-rule-platformer/blob/master/Assets/Donghyun/Script/MoveAi.cs)을 이번에는 황새에게 적용했습니다. 플레이어가 발판을 옮길 수 있어, 원래 절벽이었던 자리가 지금도 비어 있는지 확인해야 했습니다.

- **지형 감지** — 황새 앞에서 절벽 표시를 감지하면 그 지점에서 아래로 한 번 더 `Physics2D.Raycast`를 쏩니다. 바닥이 없을 때만 낭떠러지 조건을 전달합니다.
- **행동 선택** — [블록 편집기](Assets/Jaehan/Scripts/AiEditor.cs)는 조건과 거리를 플레이어가 조합한 블록과 대조합니다. 이동 코드는 돌려받은 행동과 값에 따라 점프 강도나 달리는 시간 등을 정합니다.
- **중복 방지** — 같은 발판 끝이 여러 프레임에 걸쳐 감지될 수 있습니다. 이미 처리한 충돌체와 행동을 한 쌍으로 기록해, 같은 절벽에서 점프 명령이 매 프레임 반복되지 않게 했습니다.

## Unity에서 실행하기

1. [프로젝트 버전](ProjectSettings/ProjectVersion.txt)에 맞춰 Unity **2018.2.21f1**으로 저장소 루트를 엽니다.
2. 에셋과 플러그인을 모두 불러온 뒤 `Assets/Scenes/LoadingScene.unity`를 열고 **Play**를 누릅니다.
3. [로딩 코드](Assets/LoadingScene.cs)가 [빌드 설정](ProjectSettings/EditorBuildSettings.asset)의 두 번째와 세 번째 장면을 함께 불러옵니다. 장면 순서를 유지해야 게임과 편집기가 함께 열립니다.

대회 당시의 프로토타입과 발표 자료를 보관하는 저장소입니다.

**개발** 김민수 · 이동현　 **디자인** 임재한

[발표 자료 ‘Baby delivery’(PPTX)](https://github.com/gksmfahd78/stork-delivery/blob/master/Public/ppt/3%EB%AA%85%EA%B0%99%EC%9D%802%EB%AA%85.pptx) · [제6회 하이톤 안내](https://www.facebook.com/highthon/posts/468121193874288)
