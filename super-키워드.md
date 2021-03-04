### super 키워드
1. super는 한단계 위 부모클래스의 객체를 지정할 때 사용하는 키워드이다.
2. super. 을 사용하면 부모클래스의 멤버를 참조할 수 있다.
3. super()는 생성자 내무에서만 사용이 가능하며, 부모클래스의 생성자를 호출하는데 사용한다.
4. 생성자의 첫 라인에는 반드시 this(), super()가 있어야 한다.
5. 만약 기술하지 않는다면 묵시적으로 super()가 삽입되어 부모클래스의 기본 생성자를 자동호출한다.
6. 생성자 내부에서 또다른 생성자를 호출할 때는 생성자 블록 내부 첫 라인에 기술해야 한다.

* 생략 구조
```
package supar_.basic;

public class Mother /*extends Object*/ { // Object는 자바의 최상위 클래스이다.
                                 // 자바의 모든 클래스는 Object 클래스를 상속 받는다
/*	Mother() {  // 직접 만들지 않는다면 생성자도 자동으로 만들어져 생략되어있다.
		super(); // 마찬가지
	} */
}

```
* 활용
```
package supar_.basic;

public class Student_super extends Person_super {

	
	String studentId;
	
	// 이름 나이 학번을 전달 받아서 초기화 하는 생성자 this 키워드를 사용
	
	Student_super(String name, int age, String studentId) {
		super(name, age); // 부모 클래스가 있고 멤버변수를 받아주는 생성자가 있다
		this.studentId = studentId;
	}
	
	
	String info() {
		return "이름: " + name + " 나이: " + age + " 학번:" + studentId;
	}
}

```