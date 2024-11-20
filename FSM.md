## FSM을 사용한 이유
소울라이크 장르 특성상, 보편적으로 몬스터의 패턴이 다양할수록 게임은 재미있어집니다.\
따라서, 클래스 단위로 상태를 정의한 FSM을 적용함으로써 몬스터의 공격, 이동, 추적, 경직, 정찰 등 상태에 따라
별도의 기능을 구현해서 추후에 유지 보수나 기능 추가를 용이하게 했습니다.

## 몬스터 FSM 관련 스크립트
[EnermyStateMachine.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyStateMachine.cs)\
[EnermyBaseState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyBaseState.cs)\
[EnermyAttackState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyAttackState.cs)\
[EnermyChasingState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyChasingState.cs)\
[EnermyDeadState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyDeadState.cs)\
[EnermyForceReceiver.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyForceReceiver.cs)\
[EnermyIdleState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyIdleState.cs)\
[EnermyStiffState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyStiffState.cs)\
[EnermyWanderState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyWanderingState.cs)