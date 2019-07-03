Welcome to the LearningJAVA wiki!

### Polymorphism Interface 
상속 is - a 관계에서도 다형성이 발휘될 수 있으나 다형성의 핵심은 인터페이스의 사용에 있다.  
인터페이스의 구현을 통해 클래스의 데이터 타입으로 인터페이스를 구현한다.   
Inter1 인터페이스를 C1, C2 클래스의 타입으로 만든다면 외부에서 인터페이스를 통해 제어할 수 있는건   
Inter1 = new C1, Inter1 = new C2와 같이 동일 인터페이스로 제한된 인스턴스 멤버를 제어할 수 있다.  
즉 클래스 C3가 Inter1 과 Inter2 인터페이스를 구현하고 각각 인스턴스를 생성한다면  
클래스 C3는 Inter1, Inter2를 둘다 다룰 수 있거나, Inter1만 접근 가능하거나, Inter2만 접근 가능한 다형성을 이룰 수 있다.  
