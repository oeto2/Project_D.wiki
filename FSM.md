## FSM을 사용한 이유
소울라이크 장르 특성상, 보편적으로 몬스터의 패턴이 다양할수록 게임은 재미있어집니다.\
따라서, 클래스 단위로 상태를 정의한 FSM을 적용함으로써 몬스터의 공격, 이동, 추적, 경직, 정찰 등 상태에 따라
별도의 기능을 구현해서 추후에 유지 보수나 기능 추가를 용이하게 했습니다.

## FSM 스크립트 (몬스터)
[IState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/PlayerStateMachine/IState.cs)\
[StateMacine.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/PlayerStateMachine/StateMachine.cs)\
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
 <br/>

- EnermyStateMachine.cs는 추상 클래스인 Statemachine 상속 받고 있으며,  
ChangeState()를 통해 상태를 변경할 수 있음.\
![image](https://github.com/user-attachments/assets/b6aad504-1e69-48a7-a5f7-45b9dc238825)
 <br/>

## 상태 클래스의 구조예시 (EnermyIdleState.cs)
![image](https://github.com/user-attachments/assets/2481c3bc-4047-4cc0-9d21-f80c6d987a45)
![image](https://github.com/user-attachments/assets/7a9bf341-ae95-48aa-b6db-6f3622c8baed)
- idleState의 몬스터는 일정시간 대기함. 
- 몬스터가 정찰 타입일 경우 WanderingState 상태로 변경함.
- idleState의 몬스터 감지 범위로 플레이어가 들어오면 ChasingState 상태로 변경함





