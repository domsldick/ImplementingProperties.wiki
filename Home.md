<h1><strong>Implementing Properties</h1></strong><p>

<p>The blog briefly summarizes the main essence of Implementing Properties , the usage of Fixed and Dynamic Properties and is based on the main thoughts of Steve Yegge and Martin Fowler. </p>

<h2><strong> 1) What is a Property?</strong></h2> 

<p>There are a lot of different definitions of the term "Property" all around the world. The term "Property" has a lot of meanings. On the one hand people define the term "Property" as an instance variable or data member of a class, on the other hand it is only a further information which is going in a box in a UML diagram. This blog will focus on the two definitions by Martin Fowler and Steve Yegge. <p>

<p>Martin Fowler explains the term "Property" as some information about an object that can be obtained by a query-method or updated by a modifier-method. In his purpose properties may be value types such as in Java or instances of classes. Furthermore Clients have the possibilities of using modifier-methods, like the set-method at the beginning point of creating an object or also the storing of a property as an instance variable or data member. Classes are able to get the value from other classes or getting them by going through some calculations. All these possiblities are optional ways of implementation and not necessarily at all. In Martin Fowler`s opinion the interface view is much more important then the implemention view of properties. In his mind, the essence of object-orientation is a strictly separation of interfaces from implementation. He is putting the focus on the main difference between using fixed properties and dynamic properties.<p>

<p>Steve Yegge is representing a different view of properties. In his opinion the properties are a very grateful tool of domain modeling with its own unique strengths and tradeoffs for programmers. He calls it the "Universal Design Pattern" or also "Prototype Pattern". Furthermore he mentions other terms like "Do-it-yourself Reflection" and "Adaptive Object Modeling". There are three conceptual underpinnings of the Property Pattern:<p>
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

<h2> <strong> 2) The Property Pattern in Java strong</strong></h2> <p>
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
      <td>How do you represent a fact about an object, and allow facts to be recorded about that fact. </td>
      <td>Create a separate object for each property. Facts about that property can then be made properties of that 
          object.</td>
      <td>Separate Properties</td>
     </tr>
     <tr>
      <td>How do you represent a relationshipbetween two objects? (How do you represent multi-valued dynamic properties?)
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

<p> The following code block shows a classic example of using fixed properties. Fixed properties are declared in the interface of the type. You get back the return type and deliver the name. The code block below is showing a fixed property by using the example of the player class. The person class contains three attributes: date of birth (type: Date), age (type: int) and salary (type: int). Furthermore there is a class SoccerTeam. Every member of the class Player belongs or belongs not to the class SoccerTeam.<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Date getDateOfBirth()>;</span>
    <span class="k">public int getAge();</span>
    <span class="k">public int getSalary();</span>
    <span class="k">public SoccerTeam getEmployer();</span>
    <span class="k">public void setDateOfBirth (Date newDateOfBirth);</span>
    <span class="k">public void setEmployer (SoccerTeam newEmployer);</span>
    <span class ="k">}</span>
    </code></pre></div></div>

<p> This typical implementation of fixed properties is following the so called "Get-and Set-convention"and is the most common Java-convention. It is also possible to name it after the naming of the property (i.e. DateOfBirth) and leaving out the query or modify operator. The importance lies in following the same convention all the time whether you are using stored or derived values. The implementing of modifier operations depends on whether you claim values to be directly modified or not. At this point the so called "Set-Convention"is the most used form. Furthermore you are able to choose different return types. First, there is the possiblilty of using the new value of the property (i.g. Date). Second, there is the oportunity of using the object being modified (Player). The third way is simply to return nothing (void), which is in Martin Fowler´s opinion the best choice for creating a clear difference between the return types of modifier and query operations. Another important topic are immutable properties: A property that does not change for the lifetime of class. In this case every programmer should consider human errors during implementation time. For example is the DateOfBirth an immutable property for humans, but this doesn´t mean that computer system is treating it the same way. So to hedge one´s bets, keeping this thought about human errors in mind may prevent implementing mistakes in your code.<p>

<p><strong> Summary:</strong></p>
<p> 
<ul>
  <li>
    <p> Fixed Properties are the most common from of properties</p>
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
    <p>Fixed Properties start to fail at a large amount of them and when frequently changing or changing durin runtime is necessary</p>
  </li>
</ul>
        
<h3> <strong> 2.3) The Dynamic Property </strong> </h3> <p>

<p> Fixed Properties follow the restriction by fix them at design time. For some problem situations this decision is the false solution. In this case you are able to use Dynamic Properties. For example you are building a contact system for all the Players which belong to the SoccerTeam. Players may have fixed attribute, but also unfixed attributes like vacation address, phone number or a second home address. To implement this in advance is a complicated situation and would imply renewed compiling, testing and distribution. Thats the point where Dynamic Properties have there usage:<p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span
class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="k">public Object getValueOf (String key)>;</span>
    <span class="k">public void setValueOf (String key, Object value);</span>
    <span class ="k"></span>
    <span class="k">Messi.setValueOf ("vacationAddress", anAddress);</span>
    <span class="k">Address messiVacation = (Address) messi.getValueOf ("VacationAddress");</span>
    <span class="k>}</span>
    </code></pre></div></div>


<p><h3> <strong> 2.4) The Flexible Dynamic Property </strong> </h3> <p>
<p><h3> <strong> 2.5) The Defined Dynamic Property </strong> </h3><p>
<p><h3> <strong> 2.6) The Typed Dynamic Property </strong> </h3><p>
<p><h3> <strong> 2.7) The Separate Properties </strong> </h3><p>
<p><h3> <strong> 2.8) The Typed Relationship</strong> </h3><p>
<p><h3> <strong> 2.9) The Dynamic Property Knowledge Level</strong> </h3><p>
<p><h3> <strong> 2.10) The Extrinsic Property</strong> </h3>
