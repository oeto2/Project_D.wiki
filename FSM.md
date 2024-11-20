## FSM을 사용한 이유
소울라이크 장르 특성상, 보편적으로 몬스터의 패턴이 다양할수록 게임은 재미있어집니다.\
따라서, 클래스 단위로 상태를 정의한 FSM을 적용함으로써 몬스터의 공격, 이동, 추적, 경직, 정찰 등 상태에 따라
별도의 기능을 구현해서 추후에 유지 보수나 기능 추가를 용이하게 했습니다.

## FSM 스크립트 (몬스터)
[EnermyStateMachine.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyStateMachine.cs)\
[EnermyBaseState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyBaseState.cs)\
[EnermyAttackState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyAttackState.cs)\
[EnermyChasingState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyChasingState.cs)\
[EnermyDeadState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyDeadState.cs)\
[EnermyForceReceiver.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyForceReceiver.cs)\
[EnermyIdleState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyIdleState.cs)\
[EnermyStiffState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyStiffState.cs)\
[EnermyWanderState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Enemy/StateMachine/EnemyWanderingState.cs)

## FSM 구조
- 모든 상태들은 IState를 상속받고 있음\
Enter : 상태 진입 , Exit : 상태 해제, HandleInput : 입력처리, Update : 기능구현\
![image](https://github.com/user-attachments/assets/01a792e6-4390-4366-8480-b69a57779b58)
<br/>

-  EnermyStateMachine.cs 에서 Enermy의 state들을 관리함
![화면 캡처 2024-11-20 140420](https://github.com/user-attachments/assets/83b8c63b-a5f4-4476-87ae-a2368a164e20)


