![wedder-2024-07-23T12_26_24](https://github.com/user-attachments/assets/9e9bdfb0-4e85-44ce-99bb-ffee2ed73de4)
Json 파일 : [wedder-2024-07-23T12_27_07.erd.json](https://github.com/user-attachments/files/16343333/wedder-2024-07-23T12_27_07.erd.json)


```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        string name
        string custNumber
        string sector
    }
    ORDER ||--|{ LINE-ITEM : contains
    ORDER {
        int orderNumber
        string deliveryAddress
    }
    LINE-ITEM {
        string productCode
        int quantity
        float pricePerUnit
    }
```

```mermaid

--> 깃 허브에선 이렇게
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER {
        string name
        string custNumber
        string sector
    }
    ORDER ||--|{ LINE-ITEM : contains
    ORDER {
        int orderNumber
        string deliveryAddress
    }
    LINE-ITEM {
        string productCode
        int quantity
        float pricePerUnit
    }
    
    
```

https://app.quickdatabasediagrams.com/#/d/WqViRl

```sql
Quick DBD 
-> 

OrderLine as ol 
----
OrderLineID PK int
OrderID int FK >- Order.OrderID
ProductID int FK >- p.ProductID
Quantity int

테이블명
------
변수명 제약조건 타입 >-(선 연결) 다른테이블.다른테이블의키 값
```

ERD의 핵심은 세 가지 이다. "Entity" 와 "Relationship", 그리고 "Attribute”

Entity:

Entity: 정보의 실체이며, 사람, 객체 혹은 개념

• 데이터베이스를 설계할때, 쉽게는 테이블이 Entity로 정의될 수 있다.
• 모든 Entity는 하나 이상의 식별자 (UID)를 지녀야 하며, UID가 없다면 Entity라고 할 수 없다.

```
Weak Entity
개체가 가진 속성들로는 개체를 고유하게 정의할 수 없는 개체를 의미한다.
 예를 들어, 각 교육과정에 분반이 있다고 했을때, 분반이라는 개체는 자신을 정의하는 key가 없고,
  각 교육과정에 의존하게 된다. 
1203 이라는 강의가 존재하고, 001, 002, 003..분반이 있다고 했을때,
 이 분반 이름은 따로 특징이 없고 다른 강의와도 겹칠 수 있다. 이를 단독으로 존재할 수 없고, 
 다른 개체에 의존해야 하는 Weak Entity라고 한다.
```

### [**[#Attribute (속성)](https://mslilsunshine.tistory.com/164#%25--Attribute%25---%EC%25--%25-D%EC%25--%25B--)**](https://mslilsunshine.tistory.com/164#%--Attribute%---%EC%--%-D%EC%--%B--)

- Attribute는 Entity를 구성하고 있는 구성 요소이다.
- 데이터 타입을 반드시 같이 명시해줘야 한다.
- Key Attribute( PK,FK)
    - 다른 객체들과 중복되지 않는 고유한 값을 가진 Attribute로, 객체를 식별하는 데 사용된다.
- Composite Attribute(복합 Attribute)
    - 독립적인 Attribute들이 모여서 생성된 Attribute를 의미한다.
    - 예를 들어 OO시,OO동,OO아파트 등의 독립적인 Attribute 네개가 모여서 생성된 주소 Attribute는 복합 attribute라고 할 수 있다.
- Multi-Valued Attribute(멀티 어트리뷰트)
    - 하나의 Attribute가 여러개의 값을 가지는 Attribute를 의미한다.
    - 예를 들어 하나의 영상물에 로맨스, SF, 호러 등의 여러가지 장르가 공통적으로 존재할 수 있다.
- Derived Attribute
    - 이는 다른 Attribute가 갖고 있는 값으로부터 유도된 속성을 의미한다.
    - 예를 들어 모든 상품의 총 가격을 나타내는 total이라는 속성은 상품의 가격 attribute, 상품의 개수 attribute를 곱해서 계산된 값이다. 이는 Derived Attribute이 된다.