


---


## Part (01)

# Q1)


#### Functional Requirements:

1. **Authentication**
- الـ User يعمل Log in
- الـ User يعمل Registration
- الـ User يعمل Forget Password

2. **User Dashboard**

- الـ User يقدر يشوف الـ Short Links بتاعته
- الـ User يعرف امتى معاد الـ Date Expired بتاع كل Short Link
- الـ User يقدر يحذف اى Link منهم

3. **Create Short Links**

- الـ Short Link ده يتعمل عن طريق ID وبعدين يتعمله encoding عن طريق Base62
- ممكن الـ User يستخدم الـ Custom alias انه يعمل Unique short Link 
- ممكن الـ User يستخدم حاجه زى Custom Domain وهو انه يعمل Unique Short Link زى الـ Custom alias ولكن يكون بالـ Domain الخاص بيه زى مثلا  www.monstersgate.com/a2b12qRc


4. **Reports**

- كام عدد الناس اللى ضغطوا على كل Short Links بتاعت الـ User واحصائيات عموما عن الـ Short Links حسب الـ Business


5. **Admin Dashboard** 

- احصائيات خاصه عن عدد الـ Users مثلا
- عدد الـ Links اللى اتعملت الشهر ده
- اكتر Users عندها Short Links مشهوره او مستخدمه

============================================

# Q2)

#### Non-Functional Requirements:

انا فهمت ان معانا 6 معايير بنقيم عليهم المشروع اللى هما:

- Performance
- Scalability
- Security
- Reliability & Availability
- Fault Tolerance
- Maintainability

وعرفت احدد حاجه زى الـ Security مثلا بس مفهمتش ازاى اقيس المشروع بتاعى ع المعايير دى كل ده كلام نظرى

- **Security**

- ان يكون فيه Validation للـ Login والـ Registration والـ input الخاص بـ Short code generation من اى Vulnerability زى SQL Injection / XSS
- اننا نعمل Validation للـ input الخاص بـ Short code generation ونتأكد ان اى input عباره عن URL فعلا وبيتعامل مع HTTPS Protocol


============================

# Q3)

لو انا بجد اللى هعمل الـ System ده اكيد الـ Version الاول منه هتأكد بس ان موضوع الـ Short Codes ده شغال الاول بكفاءه وبعدين اضيف موضوع الـ Target بتاع عدد الـ Links وان على كل User بيضغط على الـ Short Links بتاعته مبلغ معين


---

## Part (02)

دورت بصراحه بس المعادلات مختلفه جدا ومش فاهم مين بيودى ع فين مع انى اديته وقت والله بس يمكن محتاج تركيز وبحث اكتر



---

## Part (03)

[[Untitled.canvas]]


---

## Part (04):

1. How will you generate unique short codes (hash vs counter vs pre-generated keys)? What are the trade-offs?

- الاختيار الانسب بعد بحث هو ان كل Unique short code يتعمل عن طريق اننا ناخد الـ ID بتاعه ونعمله encoding من decimal لـ Base62 او Base64 بس مشكله الـ Base64 انه مش قابل للتطبيق مع الـ URL لانه ممكن يضيف علامات زى (+) و (/) و (=) او ممكن ناخد الـ ID نعمله Hashing بس المشكله انه هيكون مش short code

- اختيار الـ hashing عموما مش احسن حاجه لأن لو فيه اكتر من user عملو generate unique short code لنفس الـ URL هيطلعلهم نفس الـ code ووقتها لما الـ users تضغط ع الـ link مش هيتعرف الـ short code ده مين الـ user اللى عمله بالظبط

- استخدام الـ Pre-generated keys هيحتاج مساحه ف الـ Database ده غير ان لو اتنين ضغطو على generate unique short code ف نفس اللحظه ممكن يحصل Race Condition 


==============================================


2. SQL or NoSQL for storage, and why?

- هو اللى اعرفه ان الـ NoSQL مناسب ف الـ Read & Write ولكن اختيار الـ SQL مهم بسبب الـ Relationships اللى هتكون بين الـ User والـ Short codes بتاعته والـ Reports اللى ف الاخر



===============================================


3. Where does caching fit, and what eviction policy would you use?

- اللى اعرفه عن الـ Caching هو هيكون موجود ف حالات الـ read وبيكون نسخه من الـ Database الخاصه بكل short codes والـ Original URL المقابل ليها وده بيتعمل لتسريع الـ Performance بدل ما الـ User كل مره يستنى الـ Database ترد عليه بس عشان مينفعش يكون فيه نسخه تانى كامله من الـ Database ف الـ Cache وده هيأثر ع الـ Storage ف الاقل تكرارا من short codes بتتطلب ف بتفضل ف الـ Database


==============================================



4. What is the single point of failure in your design, and how do you remove it?

- لا ده موضوع كبير لو اتلاقيتله اجابه هكتبه لو لا هبقى معرفتش


---














