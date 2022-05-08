# 함수 기능 및 실행 결과<hr>
## 목차 <br>
### 1. *함수 기능 설명*  <br>
 #### * **listBurger**   
    listBurger는 사용자가 생성한 버거를 모두 확인할 수 있는 기능입니다 
    selectMenu에서 1번을 눌러서 listBurger를 실행하면, listBurger는 하나하나의 버거의 정보를 
    읽어오는 readBurger를 실행하여 버거의 정보를 확인할 수 있습니다  
    또한, listBurger 메뉴를 실행하면 내가 만든 버거의 number를 알 수 있습니다  
    (단, 사용자가 삭제한 버거의 number가 삭제되지 않으므로 버거의 개수와는 다를 수 있습니다.)  
 #### * **createBurger**   
    createBurger는 사용자가 직접 버거를 만들 수 있는 기능입니다  
    사용자가 selectMenu에서 2번을 선택하면 createBurger를 실행하게 되는데, 
    createBurger에서 사용자의 마음대로 버거의 이름, 가격, 빵의 종류, 패티의 종류, 소스의 종류를 입력할 수 있습니다. 
    이때 가격은 정수형으로만 입력이 가능합니다.  
 #### * **updateBurger**  
    updateBurger는 사용자가 특정한 버거의 정보를 교체할 수 있는 기능입니다.
    사용자가 selectMenu에서 3번을 선택하면 updateBurger를 실행하게 되는데, 
    updateBurger는 먼저 버거의 종류들을 사용자에게 보여준 뒤, 사용자에게 정보를 바꾸기를 원하는 버거의 number를 묻습니다.
    사용자가 정보를 바꾸기 원하는 버거의 number를 입력하면, 해당 버거의 정보를 수정할 수 있습니다.
 #### * **deleteBurger**  
    deleteBurger는 사용자가 특정한 버거를 삭제할 수 있도록 하는 기능입니다.
    사용자가 selectMenu에서 4번을 선택하면 deleteBurger를 실행하게 되는데, 
    deleteBurger는 먼저 버거의 종류들을 사용자에게 보여준 뒤, 사용자에게 삭제하기를 원하는 버거의 number를 묻습니다.
    사용자가 삭제할 버거의 number를 입력하면, 프로그램은 사용자에게 정말로 버거의 정보를 삭제할 것인지를 묻는데, 정말로 삭제하기를 원한다면 1을 입력해야 합니다.  
    사용자가 1을 입력하면 해당 버거는 삭제됩니다.  
 #### * **selectMenu**  
    selectMenu는 사용자에게 버거 프로그램에서 어떤 기능을 사용할 지 묻는 기능입니다.
    이때 사용자는 특정한 번호를 입력하여 어떤 기능을 수행할 지 결정합니다.
    1 : listBurger
    2 : createBurger
    3 : updateBurger
    4 : deleteBurger 
 #### * **readBurger**
    readBurger는 현재 프로그램에 저장된 버거 하나의 정보를 보여주는 기능입니다. 
    readBurger는 selectMenu에서 1번 listBurger를 선택하면 실행할 수 있습니다. 
    readBurger는 특정 버거의 정보를 직관적으로 보여주는데, 사용자가 입력한 빵, 패티, 소스의 정보를 이용하여 햄버거의 모양으로 출력합니다. 
### 2. *실행 결과*. 
  * createBurger.<br>
    createBurger의 실행화면입니다.<br>
    selectMenu에서 2번을 3번 실행하여 버거를 3개 만들어 주었습니다. 
    ![](https://raw.githubusercontent.com/ossproject2022/burgerproject/main/screenshots/create_image.png)
  * listBurger.<br>
    listBurger의 실행화면입니다.<br>
    selectMenu에서 1번을 실행하면 listBurger 내부에서 readBurger를 3번 실행하게 되어, 버거의 정보가 출력됩니다.<br>
    ![](https://raw.githubusercontent.com/ossproject2022/burgerproject/main/screenshots/read_image.png)
  * updateBurger.<br>
    updateBurger의 실행화면입니다. <br>
    selectMenu의 3번을 실행하면 listBurger를 실행하여 현재 저장된 버거의 정보를 보여주고, 원하는 버거의 정보를 수정합니다. <br> 
    콰트로치즈와퍼의 정보를 수정하였습니다. <br>
    ![](https://raw.githubusercontent.com/ossproject2022/burgerproject/main/screenshots/update_image.png)
   * deleteBurger.<br>
    deleteBurger의 실행화면입니다. <br>
    selectMenu의 4번을 실행하면 listBurger를 실행하여 현재 저장된 버거의 정보를 보여주고, 원하는 버거를 삭제합니다. <br>
    베이컨치즈와퍼를 삭제하였습니다.  <br>
    ![](https://raw.githubusercontent.com/ossproject2022/burgerproject/main/screenshots/delete_image.png)
