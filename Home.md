## Welcome

**2020-1 OSS mini project** 19팀의 프로젝트입니다.

이 프로젝트는 **2020년 4월 28일** 시작되었습니다.

이 페이지는 **프로젝트 내의 메뉴 및 기능**들을 소개하는 내용을 담고 있습니다.


***
**mini project 주제 및 설명**

**CRUD 프로그램**을 이용하여 **카페 메뉴를 관리하는 프로그램**을 만든다.
그 외에 **검색기능**과 **파일 저장,로드 함수**등을 구현하여 프로그램의 관리를 용이하게 한다. 



***
1. _product.h_ 
* 구조체 정의(MENU의 이름과 가격,사이즈,타입을 포함한다.) 
* 함수의 프로토타입 정의

    * `int cafemenu()` 사용할 옵션을 선택하는 함수
    * `int addmenu(MENU *t)` 새로운 메뉴를 등록하는 함수
    * `void readmenu(MENU t)`  메뉴를 조회하는 함수
    * `void listmenu(MENU *t[],int count)`  메뉴 리스트를 보여주는 함수
    * `int updatemenu(MENU *t)`  메뉴를 수정하는 함수
    * `int select_data_no(MENU *t[],int count)`  메뉴 리스트에서 특정 메뉴를 택하는 함수


***


2. _product.c_ 
* _product.h_ 에서 정의된 함수들을 구현



***


3. _manager.h_ 
* 함수 프로토타입 정의
* 작성된 파일을 저장 및 불러오기 기능
* 주어진 데이터 내에서 검색기능
    * `int loadData(MENU *t[])`  저장된 파일을 불러오는 함수
    * `void saveData(MENU *t[],int count)`  파일을 저장하는 함수
    * `void searchMenu(MENU *t[],int count)`  원하는 메뉴검색(이름)
    * `void searchPrice(MENU *t[],int count)` 원하는 메뉴검색(가격)
    * `void searchSize(MENU *t[],int count)` 원하는 메뉴검색(크기)
    * `void searchType(MENU *t[],int count)` 원하는 메뉴검색(타입)


***

4 _manager.c_ (작성자: 임형빈)
* _manager.h_ 에서 정의된 함수를 구현


***

각 함수 담당자
* **이태영**: 구조체 정의, CRUD기능 함수 (_product.h_, _product.c_)
* **임형빈**: 부가적인 파일 저장,로드 함수 및 검색 기능 구현 (_manager.h_, _manager.c_)


***


개발 일정
* ~4/30 : 개발 repository 생성 및 함수 프로토타입 구현
* ~5/07 : 함수 구현 및 테스트 진행 (CRUD 및 file load/save함수)
* ~5/14 : 나머지 함수 (search) 구현 및 테스트 진행
* ~5/14 : 오류 픽스 및 예외처리 수정