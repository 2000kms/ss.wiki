<h1>함수 기능 및 실행 결과</h1><hr>
<h2>목차</h2><hr>
1. *함수 기능 설명*  <br>
 * ** listBurger **   <br>
    listBurger는 사용자가 생성한 버거를 모두 확인할 수 있는 기능입니다  <br>
    selectMenu에서 1번을 눌러서 listBurger를 실행하면, listBurger는 하나하나의 버거의 정보를 <br>
    읽어오는 readBurger를 실행하여 버거의 정보를 확인할 수 있습니다  <br>
    또한, listBurger 메뉴를 실행하면 내가 만든 버거의 number를 알 수 있습니다  <br> 
    (단, 사용자가 삭제한 버거의 number가 삭제되지 않으므로 버거의 개수와는 다를 수 있습니다.) <br>    
 * **createBurger**   <br>
    createBurger는 사용자가 직접 버거를 만들 수 있는 기능입니다  <br>
    사용자가 selectMenu에서 2번을 선택하면 createBurger를 실행하게 되는데, <br>
    createBurger에서 사용자의 마음대로 버거의 이름, 가격, 빵의 종류, 패티의 종류, 소스의 종류를 입력할 수 있습니다. <br>
    이때 가격은 정수형으로만 입력이 가능합니다.  <br>
 * **updateBurger**  <br>
    updateBurger는 사용자가 특정한 버거의 정보를 교체할 수 있는 기능입니다.<br>
    사용자가 selectMenu에서 3번을 선택하면 updateBurger를 실행하게 되는데, <br> 
    updateBurger는 먼저 버거의 종류들을 사용자에게 보여준 뒤, 사용자에게 정보를 바꾸기를 원하는 버거의 number를 묻습니다.  <br>
    사용자가 정보를 바꾸기 원하는 버거의 number를 입력하면, 해당 버거의 정보를 수정할 수 있습니다. <br>
 * **deleteBurger**  <br>
    deleteBurger는 사용자가 특정한 버거를 삭제할 수 있도록 하는 기능입니다.<br>
    사용자가 selectMenu에서 4번을 선택하면 deleteBurger를 실행하게 되는데, <br>
    deleteBurger는 먼저 버거의 종류들을 사용자에게 보여준 뒤, 사용자에게 삭제하기를 원하는 버거의 number를 묻습니다.<br>
    사용자가 삭제할 버거의 number를 입력하면, 프로그램은 사용자에게 정말로 버거의 정보를 삭제할 것인지를 묻는데, 정말로 삭제하기를 원한다면 1을 입력해야 합니다.  <br>
    사용자가 1을 입력하면 해당 버거는 삭제됩니다.  <br>
 * **selectMenu**  <br>
    selectMenu는 사용자에게 버거 프로그램에서 어떤 기능을 사용할 지 묻는 기능입니다.<br>
    이때 사용자는 특정한 번호를 입력하여 어떤 기능을 수행할 지 결정합니다.<br>
    1 : listBurger<br>
    2 : createBurger<br>
    3 : updateBurger<br>
    4 : deleteBurger <br>
 * **readBurger*8  

2. *실행 결과*
