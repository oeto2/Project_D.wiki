## UI Manager에 적용된 기술
- 게임에 사용되는 UI를 프리팹으로 만들어, 필요한 시점에 생성하는 **동적 로딩 방식**을 사용함으로써 로딩시간을 줄이고,
재사용성을 높임.
 

- **싱글톤 패턴**을 적용해서 플레이어의 InputSystem의 Key와 UI의 맵핑을 원할하게 함



- **Stack**을 활용하여, ESC키를 눌러 가장 최근에 열린 팝업부터 닫을 수 있게 구성함
## UI 스크립트
[UIBase.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Base/UIBase.cs)\
[UIManager.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Managers/UIManager.cs)\
[InventoryPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/InventoryPopup.cs)\
[EquipmentPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/EquipmentPopup.cs)\
[OptionPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/OptionPopup.cs)\
[RewardPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/RewardPopup.cs)\
[LoadingMainPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/LoadingMainPopup.cs)\
[LoobyUpPopup.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/UI/Popup/LoobyUpPopup.cs)

## UI Manager 구조
### **동적로딩**
- Resourece.Load를 통해 프리팹으로 되어있는 UI를 생성할 수 있음.
- 한번 생성했던 UI일 경우 _popups 딕셔너리에서 재사용함.

![UI매니저 Resources](https://github.com/user-attachments/assets/8ed12bc6-d263-408a-99d3-8474f9256ea9)\
[UIManager.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Managers/UIManager.cs)

<br>

### **싱글톤 패턴**
- 싱글톤 패턴을 적용하여, 전역 인스턴스를 통해 UI관련 기능처리를 쉽게 할 수 있도록 함. 


![UI매니저 싱글톤](https://github.com/user-attachments/assets/c2fe06e7-f4f3-41e4-adf3-23ba6f735cd6)\
[UIManager.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/Managers/UIManager.cs)
<br>


- 인벤토리 단축키와 ShowPopup함수를 연결한 예시


![인벤토리 팝업](https://github.com/user-attachments/assets/ff2be5a0-acb6-4a1a-9e8e-9af6e6ec3f97)\
[PlayerBaseState.cs](https://github.com/oeto2/Project_D/blob/main/Assets/Scripts/PlayerStateMachine/PlayerBaseState.cs)

<br>

### **Stack을 활용한 팝업 관리**
- Stack을 활용하여, 팝업 종료시 가장 최근에 켜진 팝업부터 닫히게 구현함.

![UI매니저 Stack](https://github.com/user-attachments/assets/f136a470-884a-4c21-aafd-ee49e3d64120)\
![팝업체크](https://github.com/user-attachments/assets/4e61e6d7-4d3c-47c0-adfe-01d9b27c2d8c)
![Stack Push, PoP](https://github.com/user-attachments/assets/97fc2d10-2872-41c3-8ff2-cb560c9b0227)







