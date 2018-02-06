<h1><strong>Implementing Properties</h1></strong><p>

<p>The blog summarizes the main essence of Implementing Properties , the usage of the Property Pattern and is based on the main thoughts of Steve Yegge and Martin Fowler. In the first part the blog shortly explains the meaning of the Property Pattern and lists up some different synonyms of it. After that different forms of fixed and dynamic properties are introduced and explained by showing some short code examples. In the third part of the blog, the implementing of the Property Pattern will be explained. Finally further known applications and some conclusions will be listed. </p>

<h2><strong> 1) What is a Property?</strong></h2> 

<p>There are a lot of different definitions of the term "Property" all around the world. The term "Property" has a lot of meanings. On the one hand people define the term "Property" as an instance variable or data member of a class, on the other hand it is only a further information which is going in a box in a UML diagram. This blog will focus on the two definitions by Martin Fowler and Steve Yegge. <p>

<p>Martin Fowler explains the term "Property" as some information about an object that can be obtained by a query-method or updated by a modifier-method. In his purpose properties may be value types such as in Java or instances of classes. Furthermore clients have the possibilities of using modifier-methods, like the set-method at the beginning point of creating an object or also the storing of a property as an instance variable or data member. Classes are able to get the value from other classes or getting them by going through some calculations. All these possiblities are optional ways of implementation and not necessarily at all. In Martin Fowler`s opinion the interface view is much more important then the implemention view of properties. In his mind, the essence of object-orientation is a strictly separation of interfaces from implementation. He is putting the focus on the main difference between using fixed properties and dynamic properties.<p>

<p>Steve Yegge is representing a different view of properties. In his opinion the properties are a very grateful tool of domain modeling with its own unique strengths and tradeoffs for programmers. He calls it the "Universal Design Pattern". He compares it to the Prototype Pattern, where the reuse of behaviour or inheritance is a main content. Furthermore he mentions other terms like "Do-it-yourself Reflection" with the focus on a Property List, Anything and a Registry and "Adaptive Object Modeling", where attributes are held as a collection of properites. There are three conceptual underpinnings of the Property Pattern:<p>
<ul>
  <li>
    <p>Classes and Instances</p>
  </li>
  <li>
    <p>The Prototype Principle</p>
  </li>
  <li>
    <p>The splitting-off of instances from classes<p>
</ul>
<p> Steve Yegge also compares the properties to other important domain modeling techniques like class modeling, relational modeling, XML modeling, functional modeling or the prolog-style logical modeling. In his mind, the property pattern is the most underrated desgin tool and he is trying to demonstrate the large opportunities of using it rightfully. He is putting is focus on implementing properties by using reasonable maps. Both point of views will be explained later on in this blog.
</p>

<h2> <strong> 2) Approaches in Property Modeling </strong></h2> <p>
<h3> <strong> 2.1) Fixed Properties versus Dynamic Properties</strong> </h3> <p>

<p> Alomost every object needs properties at the beginning of its creation. There are a lot of ways using properties, for example every soccer team may have a captain, a book may have a isbn number or a person may have a name. Martin Fowler is speaking about two fundamental differences in using the property pattern, the fixed and dynamic properties. Different kind of problems can be solved by using the right option. Most of the time with fixed properties, but there are also situations where various dynamic properties are the right solution of implementing and solving problems. The following table gives an overview of the different kinds of properties, which Martin Fowler is demonstrating: </p>


<table>
  <thead>
    <tr>
      <th>Problem</th>
      <th>Solution</th>
      <th>Name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>Give it a specific attribute for that fact. This will translate to a query method and probably an update method 
          in a programming language.</td>
      <td> Fixed Property </td>
    </tr>
    <tr>
      <td></td>
      <td>Provide a parameterizable attribute which can represent different properties depending on the parameter</td>
      <td>Dynamic Property</td>
    </tr>
    <tr>
      <td></td>
      <td>Provide an attribute parameterized with a string. To declare a property just use the string.</td>
      <td>Flexible Dynamic Property</td>
    </tr>
    <tr>
      <td></td>
      <td>Provide an attribute parameterized with an instance of some type. To declare a property create a new instance of 
          that type.</td>
      <td>Defined Dynamic Property</td>
    </tr>
    <tr>
      <td></td>
      <td>Provide an attribute parameterized with a instance of some type. To declare a property create a new instance of 
          the type and specify the value type of the property.</td>
      <td>Typed Dynamic Property</td>
    </tr>
    <tr>
      <td>How do you represent a fact about an object and allow facts to be recorded about that fact. </td>
      <td>Create a separate object for each property. Facts about that property can then be made properties of that 
          object.</td>
      <td>Separate Properties</td>
     </tr>
     <tr>
      <td>How do you represent a relationship between two objects? (How do you represent multi-valued dynamic properties?)
      </td>
      <td>Create a relationship object for each link between the two objects. Give the relationship object a type object 
          to indicate the meaning of the relationship. (The type object is the name of the multi-valued property.) </td>
      <td>Typed Relationship </td>
     </tr>
     <tr>
      <td>How do you enforce that certain kinds of objects have certain properties when you use dynamic properties? </td>
      <td>Create knowledge level to contain the rules of what types of objects use which types of properties.</td>
      <td>Dynamic Property Knowledge Level</td>
     </tr>
     <tr>
      <td>How do you give an object a property without changing its interface</td>
      <td>Make another object responsible for knowing about the property.</td>
      <td>Extrinsic Property</td>
  </tbody>
</table>

<h3> <strong> 2.2) The Fixed Property </strong> </h3><p>

<p> The following code block shows a classic example of using fixed properties. Fixed properties are declared in the interface of the type. You get back the return type and deliver the name. The code block below is showing a fixed property by using the example of the class Player. The class Player contains three attributes: date of birth (type: Date), age (type: int) and salary (type: int). Furthermore there is a class SoccerTeam. Every member of the class Player belongs or belongs not to the class SoccerTeam.<p>

<div class="language-java highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Date getDateOfBirth()>;</span>
    <span class="k">public int getAge();</span>
    <span class="k">public int getSalary();</span>
    <span class="k">public SoccerTeam getEmployer();</span>
    <span class="k">public void setDateOfBirth (Date newDateOfBirth);</span>
    <span class="k">public void setEmployer (SoccerTeam newEmployer);</span>
    <span class ="k">}</span>
    </code></pre></div></div>

<p> This typical implementation of fixed properties is following the so called "Get-and Set-convention"and is the most common Java-convention. It is also possible to declare it after the naming of the property (e.g. DateOfBirth) and leaving out the query or modify operator. The importance lies in following the same convention all the time whether you are using stored or derived values. The implementing of modifier operations depends on whether you claim values to be directly modified or not. At this point the so called "Set-Convention"is the most used form. Furthermore you are able to choose different return types. First, there is the possiblilty of using the new value of the property (e.g. Date). Second, there is the opportunity of using the object being modified (Player). The third way is simply to return nothing (void), which is in Martin Fowler´s opinion the best choice for creating a clear difference between the return types of modifier and query operations. Another important topic are immutable properties: A property that does not change for the lifetime of class. In this case every programmer should consider human errors during implementation time. For example is the DateOfBirth an immutable property for humans, but this doesn´t mean that a computer system is treating it the same way. So to hedge one´s bets, keeping this thought about human errors in mind may prevent implementing mistakes in your code.<p>

<p><strong> Summary:</strong></p>
<p> 
<ul>
  <li>
    <p> Fixed Properties are the most common form of properties</p>
  </li>
  <li>
    <p>Simple and convenient in using and solving most problem situations</p>
  </li>
  <li>
    <p>Possibility of using query and modifier operations</p>
  </li>
  <li>
    <p>Fixed Properties always should be the first choice of implenting properties<p>
  </li>
  <li>
    <p>Fixed Properties start to fail at a large amount of them and when frequently changing or changing during runtime is necessary</p>
  </li>
</ul>
        
<h3> <strong> 2.3) The Dynamic Property </strong> </h3> <p>

<p> Fixed Properties follow the restriction by fix them at design time. For some problem situations this decision is the false solution. In this case you are able to use Dynamic Properties. For example you are building a contact system for all the Players which belong to the SoccerTeam. Players may have fixed attributes, but also unfixed attributes like vacation address, phone number or a second home address. To implement this in advance is a complicated situation and would imply renewed compiling, testing and distribution. Thats the point where Dynamic Properties have there usage.
Dynamic Properties give a parameterizable attribute wich can be represent different properties on the parameter. There is always the possiblity to add properties at run time, but the implementation may be unclear and really complex itself. There are a lot of different variations of dynamic property implementations, which will be explained in the blog below.<p>

<p><h3> <strong> 2.4) The Flexible Dynamic Property </strong> </h3> <p>

<p>The Flexible Dynamic Property is the easiest form of implemtation. In this case you provide an attribute paramterized with a string. The Property himself is declared by just using the string.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Object getValueOf (String key);</span>
    <span class="k">public void setValueOf (String key, Object value);</span>
    <span class ="k"></span>
    <span class="k">Messi.setValueOf ("vacationAddress", anAddress);</span>
    <span class="k">Address messiVacation = (Address) messi.getValueOf ("VacationAddress");</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p> The code example shows the adding off a vacation address property to the person "Messi". A method getValueOf is implemented with a string key as parameter. The setValueOf-Method by a key-value pair with a string parameter as key and the object parameter as value. So adding properties add runtime are fast to implement, but the Flexible Dynamic Property is complicated in adding substitution for operations. In this case the client has to add a trap in the general accessor by using some if-conditions: <p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Object getValueOf (String key);</span>
    <span class="k">if (key = "VacationAddress") return calculatedVacationAddress();</span>
    <span class="k">if (key = "VacationPhone") return getVacationPhone();</span>
    <span class="k"> // else return stored value </span>
    <span class="k">}</span>
    </code></pre></div></div>

<p>To sum it up, the Dynamic Flexible Property shows the simple adding of dynamic properties at its best and there is no recompiling of the class necessary. But the reduction of clarity of dependencies is intense and the possibility of design-time checking is lost. <p>

<p><h3> <strong> 2.5) The Defined Dynamic Property </strong> </h3><p>

<p> An enlargement of the Flexible Dynamic Propertiy is the so called Defined Dynamic Property. It provides an attribute parameterized with an instance of some type. The property is declared then by creating a new instance of that type.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Object getValueOf (ContactType key);</span>
    <span class="k">public void setValueOf (ContactType key, Object value);</span>
    <span class="k">}</span>
    <span class ="k"></span>
    </code></pre></div></div>

<p> The implementation is very similar to the Felxible Dynamic Property, but the key is limited by the instances of ContactType. Furthermore the adding during runtime is still possible. The code below shows a possible class ContactType.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">ContactType</span><span class="p">{</span>
    <span class="k">public static Enumeration instances();</span>
    <span class="k">public boolean hasInstanceNamed (String name);</span>
    <span class="k">public static ContactType get (String name);</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p> The Defined Dynamic Property is also conmplicated in substitution for operations. A possible way to solve this problem is the so called checking by implementing some if-conditions. The code below shows a clean-up code example.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public static ContactType get (String name) {</span>
    <span class="k">if (! hasInstanceNamed (name))</span>
    <span class="k">throw new IllegalArgumentException</span>
    <span class="k">("No such contact type");</span>
    <span class="k">// return the contact type</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p> All in all the Defined Dynamic Property is a useful enlargement of the Flexible Dynamic Property. The keys are limited by the instance of contact type with the possibility of adding properties at run time. By using the checking-method, the client is able to look up a list with all legal keys. But still the problem of difficult substitution for operations exists. <p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">ContactType</span><span class="p">{</span>
    <span class="k">public static Enumeration instances();</span>
    <span class="k">public boolean hasInstanceNamed (String name);</span>
    <span class="k">public static ContactType get (String name);</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p><h3> <strong> 2.6) The Typed Dynamic Property </strong> </h3><p>

<p>The Typed Dynamic Property is a additional enlargement of the Defined Dynamic Property. Therefore you provide an attribute parameterized with an instance of some type. The client just declares a property by creating a new instance of that type and specifies the value type of the property. The code implements the class Player by using a Typed Dynamic Property and the checking-method.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Object getValueOf (ContactType key);</span>
    <span class="k">public void setValueOf (ContactType key, Object value);</span>
    <span class="k">if (!key.getValueType().isInstance(value))</span>
    <span class="k">throw IllegalArgumentException</span>
    <span class="k">("Incorrect type for property")</span>
    <span class="k">// set the value</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p>Instances of the contact type indicates the properties the Player has and the type of each property. The type is constraining the value.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">ContactType</span><span class="p">{</span>
    <span class="k">public class getValueType();</span>
    <span class="k">public contactType (String name, Class valueType);</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p>The main advantage of the Typed Dynamic Property are the Instances of contact type, which are suggesting what properties the Player has and the type of each property. Furthermore the constraining of the value by the type is a very useful enlargement. The possiblity of run time checking by using checking methods avoids errors and there is a good usage for stronlgy typed environments.<p>


<p><h3> <strong> 2.7) The Separate Properties </strong> </h3><p>

<p> The next form of a dynamic property is the so called Defined Dynamic Property. The client creates a separate object for each property. Facts about that property can then be made properties of that object. It is a further enlargement of the Typed Dynamic Property. The code below shows the implementing of the class ContactProperty and class Player.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">ContactProperty</span><span class="p">{</span>
    <span class="k">public object getValue();</span>
    <span class="k">public Class getType();</span>
    <span class="k">public ContactType getIndex();</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p>The Separate Property makes the Property it`s own object. The client is able to describe more details about the property within the class and it represents just another form of the Typed Dynamic Property. <p>

<p><h3> <strong> 2.8) The Typed Relationship</strong> </h3><p>

<p>The named examples of dynamic properties above had the focus on Single-valued associations for each key. But there are also the possiblities of implementing Multi-Valued associations. One Possibility to fix this is the Typed Relationship. The client creates a relationship object for each link between the two objects and gives the relationship object a type object to indicate the meaning of the relationship itself. The type object is the name of the multi-valued property. The code below shows a possible implementation of a Typed Relationship.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Skill</span><span class="p">{</span>
    <span class="k">public Skill (Player player, Skill skill, SkillType type);</span>
    <span class="k">public void terminate();</span>
    <span class="k">}</span>
    </code></pre></div></div>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Enumeration getSkills();</span>
    <span class="k">public void addSkill (Skill skill, SkillType type);</span>
    <span class="k">}</span>
    </code></pre></div></div>

<p> The Typed Relationship is perfect for bi-directional relationships and easy to implement. The client can also provides a simple point to add properties into the relationship. <p>
 
<p><h3> <strong> 2.9) Further Dynamic Properties</strong> </h3><p>

<p> There are many forms of Dynamic Properties. The listed properties above are the most common ones of implementations, but in this chapter two further forms are shortly introduced. The first one is the so called Dynamic Property Knowledge Level, which answers the question how the client enforces that certain kinds of objects have certain properties when the client is using dynamic properties. In this case he is creating a knowledge level to contain the rules of what types of objects are using which types of properties. There can be more types of the class Player. Imagine you have a goalkeeper and a forward, which need the access to different properites with different skills in it. This point is also called the Roles Pattern.<p>
<p> Another form is the Extrinsic Property. It answers the questions how a client gives an object a property without changing its inferface. The client is making another object responsible for knowing about the property. A good example is a connection system, where a connection manager is controlling the properties of every connection, for example is busy or is free. He opens and closes new connections and is responsible for the administration of all properties and connections.<p>


