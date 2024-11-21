## UI Manager에 적용된 기술
- 로딩시간을 줄이고, UI의 재사용성을 높이기 위해 Scene에 사용할 UI를 미리 올려놓는 방식이 아니라,
 프리팹으로 만들어 필요한 시점에 UI를 생성하는 **동적 로딩 방식**으로 처리함

- **싱글톤 패턴**을 적용해서 플레이어의 InputSystem의 Key와 UI의 맵핑을 원할하게 함

- **Stack**을 활용하여, ESC키를 눌러 가장 최근에 열린 팝업부터 닫을 수 있게 구성함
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

- EnermyStateMachine.cs 에서 Enermy의 state들을 관리함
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