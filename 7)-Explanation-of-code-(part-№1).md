<h2 align="center">Explanation of code</h2>
<p>In this documentation I have given explanations of how this Quiz Application works. During the creation of the application, I adhered to this <b>architecture concept</b> (class names are completely different):</p>
<p align="center"><img src="https://lh3.googleusercontent.com/zJLCysKZOC_BlNpe6rA6fPAilpz7Ut_Ck8PHQuBZqkl2QMBgyRJO-bO1XHR-Dt3LvAkh3cEttpXrJZcDuisA5jHEFrs7gpKysPOoSnU_DM1iKO2N_t06f7kbhLKI8ab3aN_lVIm5mAMy1spevy_ZsqB1Jb166fEZoVz9X-KyGLPlgMY9sfXHY2iQMmcuo3eRzyKGVNEzjET3LhasUJRMtVODeg4qLz_6KSGGMJBNOVdp8VgGn9FmK5oFxesnhq2qsy1LXIvAO2vGTMw2m1-QWBT4msYb6LQwSapUX8YgprXrazpTf37nHLoebhRIdHUUBVCtDVXA8sFtkSsJ0FbAX2BMZttYnX_miIZRhe1wdM7Gnso_XF621cfh0hJi7AL_oSD-n4wLopDw3cToptWr62seiffAistsYhoi1bKY9S1Qmha9HzRnq7LR0FECMB3mj9KOWV4ouZr6UW_mIGQKGmJIjZ6JEkq8UpXqSRoEkTiKGVNL_z_PeSKmcwKE3zRkfHfa0dvPQi14lBDNsJom8T8iIOwdO59mSEfTMcwFcF1teozHHx8c0x5IeL4UKvsIaypiwel7SNsboWNWPYmCJW4fVjmftIB1duCKopeoWC3_HHs2WgbP097rTXuaIkgg1kKkseTiXK3FNC4s7CzEdlWdpUwdE-d1V_SLuNbUHUN_QRQx8t5acW3gHegq=w1006-h568-no?authuser=1"/></p>
<p>You can also see the documentation at this link, thanks to which the front-end developer will be more clear with how to work with the API.</p>
<p>Link to <b>Swagger: </b><a href="https://quiz-spring-boot-app.herokuapp.com/swagger-ui.html#/">https://quiz-spring-boot-app.herokuapp.com/swagger-ui.html#/</a></p>
Login: <b>admin</b> & Password: <b>password</b>
<p align="center"><img src="https://lh3.googleusercontent.com/sUTUt-9-I0yY5T5ViFCw8H5iBir0gn9x99UBVDaRinoqQ0I2Gs45EaOsjTMDH11PoOM4te5KoIWwWe13dN8Qmmdz21cN5elMvFSfGy22CkzaLXCB3P3zOD4c98caE7R7TI7RrYAa6JJoVq8rn-QZ1smXvoH3jRsUbcdPjyJCqIp0WdHdPZ3g7_u50nijKdUZV0bJl6ji7v3f7p8V0W68urw8FhsD_xSyc5ggksAk9sOlQh12INq51MBtb9XL0AAUWhbKpAmLyoybQiKe5AF8K2HItggLcI2GyCOTlzku_NspiJjK3jKM0xUazsiA1SY1RWmQwsyFenEhQNy7WgIrmYwJcb1ETG8QXnqZozzC_hTUI782wPeXP_hYDvM81EXd4nDfo7w2rpV7SEal3O1b_qkIb1MMgfesSBT831ROCCWBp9-oi8ejKdb4c4QwMA2kvALQ6gOugxQAYfkQi3Gqb_6GzZ75x0OVtdbbq_lTUU4yQnznomAqUlgyB8trMYwFt21vhnHUpniN141mrLATcEXctcrkhwAACVj5AoLo6-lbKOdo0GC985fIFWrc3VFU0eDwiWiqnfZ8tMGg9eejTzN7QzmW21BH9AaUJp1KastYctrOJLPZ2QnPs43bcg5XI6ieszTItJsEXYriT8rE3GTPRKuwW7B_pBJnn-dzeh-leV8tBA9kFMakQXwz=w977-h587-no?authuser=1"/></p>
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
----------------------------

