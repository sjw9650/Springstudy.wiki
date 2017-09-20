## 1.8 XML을 이용한 설정

###### DI 컨테이너인 스프링을 도입하면서부터는 애노테이션을 추가해서 DI 작업에 참고하는 일종의 참고정보로 사용되고 었다. 본격적인 범용 DI 컨테이너를 사용하면서 오브젝트 사이의 의존정보는 일일이 자바 코드로 만들어주려면 번거롭다.

번거로움을 해결 하기 위해 XML을 이용하여 DI 의존관계 설정정보를 만들 수 있다. 

#### XML 설정

빈 설정 파일  @Configuratio -> < beans>  <br>
빈의 이름  @Bean methodname -> < bean id = "methodname"  <br>
빈의 클래스 return new BeanClass(); -> class ="com.springstudy.BeanClass"




XML 에서는 < property> 태그를 사용해 의존 오브젝트와의 관계를 정의한다. < property> 태그는 name과 ref 라는 두 개의 애트리뷰트를 갖는다. name은 프로퍼티의 이름이다. 이 프로퍼티 이름으로 수정자 메소드를 알 수 있다. ref는 수정자 메소드를 통해 주입해줄 오브젝트의 빈 이름이다.

userDao.setConnectionMaker(connectionMaker()); 은 다음과 같은 xml 을 갖는다.
<pre><code>< beans>
< bean id="connectionMaker" class="springbook.user.dao.DConnectionMaker" />
< bean id="userDao" Class="springbook.user.dao.UserDao"
< properπty name="connectionMaker" ref="connectionMaker" />
< /bean>
< /beans>
</code></pre>

< property> 태그의 name과 ref는 그 의미가 다르므로 이름이 같더라도 어떤 차이가 있는지 구별할 수 있어야 한다. name 애트리뷰트는 DI에 사용할 수정자 메소드의 프로퍼티 이름이며, ref 애트리뷰트는주입할오브젝트를 정의한 빈의 ID다.

#### XML을 이용하는 애플리케이션 컨텍스트

XML 에서 빈의 의존관계 정보를 이용하는 IoC/DI 작업에는 GenericXmlApplicationContext를 사용한다. GenericXmlApplicationContext 의 생성자 파라미터로 XML 파일의 클래스패스를 지정해주면 된다.

xml 설정 정보를 담은 applicationContext.xml

<pre><code>
< ?xml version="1.0" encding= "UTF-8" >
< beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www .w3 .org/2Ð01/XMLSchema-instance"
xsi:schemaLocation="http://www.springframework.org/schema/beans
http ://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
< bean id="connectionMaker" class=springbook.user.dao.DConnectionMaker" />
< bean id="userDao", class="springbook.user.dao.UserDao">
< property name="connectionMaker" ref="connectionMaker" />
< /bean>
< /beans>
</code></pre>
<code>
ApplicationContext context = new GenericXmlApplicationContext(
"applicationContext.xml");
</code>

####DataSouse 인터페이스로 변환
###### 앞서 예시로 들었던 DB에서 커넥션을 가져오는 오브젝트의 기능을 추상화해서 비슷한 용도로 사용할 수 있게 만들어진 DataSourc라는 인터페이스가 존재한다. 

Datasource 인터페이스
<pre><code>
package javax .sql

public interface DataSource extends CommonDataSource,Wrapper { 
	Connection getConnection() throws SQLException;
...
}
</code></pre>

DataSource를 사용하는 UserDao
<pre><code> import iavax.sQl.DataSource;
public class UserDao {
	private DataSource dataSource;

	public void setDataSource(DataSource dataSource) {
	this.dataSource = dataSource;
	}

	public void add(User user) throws SQLException {
	Connection c = dataSource.getConnection();
	}
}
</code></pre>

DataSouce 타입의 datasouce 빈 정의 메소드
<pre><code>@ßean
public DataSource dataSource() {
	SimpleDriverDataSource dataSource = new SimpleDriverDataSource();
	dataSource.setDriverClass(com.mysql.jdbc .Driver .class);
	dataSource.setUrl(" jdbc :mysql : / /localhost/springbook");
	dataSource.setUsername("spring");
	dataSource.setPassword( “book ");
}
</code></pre>

##### DataSouce를 XML 설정방식으로 변경
<pre>
<code>< bean id="dataSource" class="org.springframework.jdbc.datasource.SimpleDriverDataSource" />
</code></pre>

###### 프로퍼티의 값 주입

<pre><code>< property name="driverClass" value="com.mysql. jdbc.Driver" />
< property name="url" value="jdbc:mysql://localhost/springbook" />
< property name="username" value="spring" />
< property name="password" value="book" />
</code></pre>

##### Value 값 자동 변환
스프링이 프로퍼티의 값을 수정자 메소드의 따라미터
타입을 참고로 해서 적절한 형태로 변환해주기 때문이다. setDriverClass() 메소드의 파라미터 타입이 Class 임을확인하고 "com.mysql.jdbc.Driver" 라는 텍스트 값을 com.mysql.jdbc.Driver.class 오브젝트로 자동 변경해주는 것이다. 내부적으로 디음과 같이 변환작업이 일어난다고생각하면된다.
<pre><code>
Class driverClass = Class .forName("com.mysql. jdbc. Driver");
dataSource.setDriverC1ass(driverC1ass);</code>

</pre>
스프링은 value에 지정한 텍스트 값을 적절한 자바 타입으로 변환해준다. Integer,Double, String, Boolean 같은 기본 타입은 물론이고 Class, URL, File, Charset 같은 오브젝트로 변환할 수도 있다.
