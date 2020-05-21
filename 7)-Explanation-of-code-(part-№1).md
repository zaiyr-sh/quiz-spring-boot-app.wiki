<h2 align="center">Explanation of code</h2>
<p>In this documentation I have given explanations of how this Quiz Application works. During the creation of the application, I adhered to this <b>architecture concept</b> (class names are completely different):</p>
<p align="center"><img src="https://lh3.googleusercontent.com/pw/ACtC-3e1RFMnMVYM8osu0nAd3ZVi5A63j3uxLBxe4ecfuL0kqM86T1OI4fYXAualKPKDENVOzFz2UxPLep2jCw0XXIYkh7flNxDixPxqrwbS9s7-uyFhN9A69L3sxmUVVFu79sR1jxTRkaG_jhMnBgslBzo=w1006-h568-no?authuser=1"/></p>
<p>You can also see the documentation at this link, thanks to which the front-end developer will be more clear with how to work with the API.</p>
<p>Link to <b>Swagger: </b><a href="https://quiz-spring-boot-app.herokuapp.com/swagger-ui.html#/">https://quiz-spring-boot-app.herokuapp.com/swagger-ui.html#/</a></p>
Login: <b>admin</b> & Password: <b>password</b>
<p align="center"><img src="https://lh3.googleusercontent.com/pw/ACtC-3dmK1xpOdOtACc4ftJxF0MdbpTPCLdiZUSOci7A5JE7oE7wBoBncqDzbiHzk1KDcgbF17GxlORSWK69fKp-z1gCLYWeZV0RzHymigfCJDWqkVkAgj5bLVOfd1_kbfc_pzoPvYFKUem7K2XyJ9rh9GI=w977-h587-no?authuser=1"/></p>
<p>I have explained here step by step so that it will surely help users to become more user friendly with it. For this application I created 11 folders each of which has its own purpose. I will tell
about each separately in order of their location in my application. Below are my explanations:</p>
<h4>:large_orange_diamond: Config: </h4>
<p>There are three files in this folder: <b>SwaggerConfig.java</b>, <b>WebConfig.java</b>, <b>WebSecurityConfig.java</b>.</p>
<p>● Swagger Config</p>
<p>Swagger needs for simplify API development for teams with the Swagger open source and professional toolset which helps design and document your APIs at scale. With 
<b>@EnableSwagger2</b> annotation and <b>springfox-swagger2</b> and <b>springfox-swagger-ui</b> dependencies I customized Swagger for comfortable reading API documentation.</p>
<p>● WebConfig</p>
<p>This class is responsible for the ability to make HTTP requests from different platforms. Because the backend part I have is on <b>Heroku</b>, and the frontend part is on <b>Firebase</b>. I used <b>@CorsRegistry</b> annotation that enables CORS for the whole application</p>
<p>● WebSecurityConfig</p>
This class is responsible for the configuration of the token, password encoding and the configuration of the HTTP security.
<h4>:large_orange_diamond: Filters: </h4>
<p>There is only one file in this folder: <b>JwtRequestFilter.java</b></p>
<p>● JwtRequestFilter</p>
<p>This class is responsible for filtering the requested token.</p>
<h4>:large_orange_diamond: Entities: </h4>
<p>There are two files in this folder: <b>AnswerEntity.java</b>, <b>QuestionEntity.java</b>.</p>
<p>Entities in JPA are nothing but POJOs representing data that can be persisted to the database. An entity represents a table stored in a database. Every instance of an entity represents a row in the table.</p>
<p>● AnswerEntity</p>
<p><b>AnswerEntity.java</b> class is responsible for represents a table of answers that stored in a database.</p>
<p>● QuestionEntity</p>
<p><b>QuestionEntity.java</b> class is responsible for represents a table of answers that stored in a database.</p>
<h4>:large_orange_diamond: Repositories: </h4>
<p>There is only one file in this folder: <b>QuestionRepository.java</b></p>
<p><b>@Repository</b> is a Spring annotation that indicates that the decorated class is a repository. A repository is a mechanism for encapsulating storage, retrieval, and search behavior which emulates a collection of objects. It is a specialization of the <b>@Component</b> annotation allowing for implementation classes to be autodetected through classpath scanning.
<p>In this folder all interfaces extend <b>CrudRepository</b>.</p>
<p><b>CrudRepository</b> is a Spring Data interface for generic CRUD operations on a repository of a specific type. It provides several methods out of the box for interacting with a database.</p>
<p>The <b>QuestionRepository.java</b> interface class has <b>findById</b> for getting the question by id and <b>findByQuestionContent</b> for getting the full list of questions</p>


<h4>:large_orange_diamond: Implementations: </h4>
<p>There is only one file in this folder: <b>QuestionServiceImplementation.java</b></p>
<p>This class is needed to implement the methods that I use in API</p>
<p>Here I used <b>ModelMapper</b> library for mapping objects. Applications often consist of similar but different object models, where the data in two models may be similar but the structure and concerns of the models are different. Object mapping makes it easy to convert one model to another, allowing separate models to remain segregated.</p>
<p><a href="http://modelmapper.org/">Link to the library</a></p>
<p>The goal of <b>ModelMapper</b> is to make object mapping easy, by automatically determining how one object model maps to another, based on conventions, in the same way that a human would - while providing a simple, refactoring-safe API for handling specific use cases.</p>
<ol>
<li><b>getAllQuestions()</b> - for getting the full list of questions</li>
<li><b>createQuestion()</b> - for creating question</li>
<li><b>deleteQuestionById()</b> - for deleting question by id</li>
<li><b>getQuestionById()</b> - for getting question by id</li>
<li><b>addAnswerToQuestion()</b> - for adding answer options to question</li>
</ol>

