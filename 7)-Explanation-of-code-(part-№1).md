<h2 align="center">Explanation of code</h2>
<p>In this documentation I have given explanations of how this Quiz Application works. I have explained here step by step so that it will surely help users to become more user friendly with it. For this application I created 11 folders each of which has its own purpose. I will tell
about each separately in alphabetical order. Below are my explanations:</p>
<h4>:large_orange_diamond: Config: </h4>
<p>There are three files in this folder: <b>SwaggerConfig.java</b>, <b>WebConfig.java</b>, <b>WebSecurityConfig.java</b>.</p>
<p>● Swagger Config</p>
<p>Swagger needs for simplify API development for teams with the Swagger open source and professional toolset which helps design and document your APIs at scale. With 
<b>@EnableSwagger2</b> annotation and <b>springfox-swagger2</b> and <b>springfox-swagger-ui</b> dependencies I customized Swagger for comfortable reading API documentation.</p>
<p>● WebConfig</p>
<p>This class is responsible for the ability to make HTTP requests from different platforms. Because the backend part I have is on <b>Heroku</b>, and the frontend part is on <b>Firebase</b>. I used <b>@CorsRegistry</b> annotation that enables CORS for the whole application</p>
<p>● WebSecurityConfig</p>
----------------------------
<h4>:large_orange_diamond: Filters: </h4>
<p>There is only one file in this folder: <b>JwtRequestFilter.java</b></p>
<p>● JwtRequestFilter</p>
----------------------------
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
----------------------------

