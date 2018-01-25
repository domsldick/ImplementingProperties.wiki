<h1><strong>Implementing Properties</h1></strong><p>

<p>The blog briefly summarizes the main essence of Implementing Properties , the usage of Fixed and Dynamic Properties and is based on the main thoughts of Steve Yegge and Martin Fowler. </p>

<h2><strong> 1) What is a Property?</strong></h2> 

There are a lot of different definitions of the term "Property" all around the world. The term "Property" has a lot of meanings. On the one hand people define the term "Property" as an instance variable or data member of a class, on the other hand it is only a further information which is going in a box in a UML diagram. This blog will focus on the two definitions by Martin Fowler and Steve Yegge. <p>

Martin Fowler explains the term "Property" as some information about an object that can be obtained by a query-method or updated by a modifier-method. In his purpose properties may be value types such as in Java or instances of classes. Furthermore Clients have the possibilities of using modifier-methods, like the set-method at the beginning point of creating an object or also the storing of a property as an instance variable or data member. Classes are able to get the value from other classes or getting them by going through some calculations. All these possiblities are optional ways of implementation and not necessarily at all. In Martin Fowler`s opinion the interface view is much more important then the implemention view of properties. In his mind, the essence of object-orientation is a strictly separation of interfaces from implementation. He is putting the focus on the main difference between using fixed properties and dynamic properties.<p>

Steve Yegge is representing a different view of properties. In his opinion the properties are a very grateful tool of domain modeling with its own unique strengths and tradeoffs for programmers. He calls it the "Universal Design Pattern" or also "Prototype Pattern". Furthermore he mentions other terms like "Do-it-yourself Reflection" and "Adaptive Object Modeling". There are three conceptual underpinnings of the Property Pattern:<p>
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


### 2) The Property Pattern in Java <p>
#### 2.1) Fixed Properties versus Dynamic Properties <p>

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

#### 2.2) The Fixed Property <p>

<p> The following code block shows a classic example of using fixed properties. Fixed properties are declared in the interface of the type. You get back the return type and deliver the name. The code block below is showing a fixed property by using the example of the player class. The person class contains three attributes: date of birth (type: Date), age (type: int) and salary (type: int). Furthermore there is a class SoccerTeam. Every member of the class Player belongs or belongs not to the class SoccerTeam. The relations of the two classes is also visualized by the UML-diagramm above.

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">class</span> <span class="nc">Player</span><span class="p">{</span>
    <span class="kt">public Date</span> <span class="n">getDateOfBirth()</span><span class="p">;</span>
    <span class="k">public int</span><span class="o">getAge</span>
    <span class="n">public Quantt</span><span class="p">()</span> <span class="o">:</span><span class="n">n</span><span class="p">(</span><span class="mi">0</span><span class="p">)</span> <span class="p">{}</span>
    <span class="kt">void</span> <span class="k">operator</span><span class="p">()(</span><span class="kt">int</span> <span class="n">v</span><span class="p">)</span>
    <span class="p">{</span>
        <span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="n">v</span> <span class="o">&lt;&lt;</span> <span class="s">" "</span><span class="p">;</span>
        <span class="n">n</span><span class="o">++</span><span class="p">;</span>
    <span class="p">}</span>
    <span class="kt">int</span> <span class="n">Count</span><span class="p">()</span> <span class="p">{</span> <span class="k">return</span> <span class="n">n</span><span class="p">;}</span>
<span class="p">};</span>
</code></pre></div></div>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="kt">int</span> <span class="n">values</span><span class="p">[]</span> <span class="o">=</span> <span class="p">{</span><span class="mi">1</span><span class="p">,</span><span class="mi">2</span><span class="p">,</span><span class="mi">3</span><span class="p">,</span><span class="mi">4</span><span class="p">,</span><span class="mi">5</span><span class="p">};</span>
<span class="n">std</span><span class="o">::</span><span class="n">vector</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">v</span> <span class="p">(</span><span class="n">values</span><span class="p">,</span> <span class="n">values</span> <span class="o">+</span> <span class="mi">5</span><span class="p">);</span>
<span class="n">Print</span> <span class="n">p</span> <span class="o">=</span> <span class="n">for_each</span><span class="p">(</span><span class="n">v</span><span class="p">.</span><span class="n">begin</span><span class="p">(),</span><span class="n">v</span><span class="p">.</span><span class="n">end</span><span class="p">(),</span> <span class="n">Print</span><span class="p">());</span> <span class="c1">//1 2 3 4 5
</span><span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="s">"</span><span class="se">\n</span><span class="s">Count of digits: "</span> <span class="o">&lt;&lt;</span> <span class="n">std</span><span class="o">::</span><span class="n">to_string</span><span class="p">(</span><span class="n">p</span><span class="p">.</span><span class="n">Count</span><span class="p">());</span>    
</code></pre></div></div>
#### 2.3) The Dynamic Property <p>
#### 2.4) The Flexible Dynamic Property <p>
#### 2.5) The Defined Dynamic Property <p>
#### 2.6) The Typed Dynamic Property <p>
#### 2.7) The Separate Properties <p<
#### 2.8) The Typed Relationship<p>
#### 2.9) The Dynamic Property Knowledge Level<p>
#### 2.10) The Extrinsic Property






















<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">class</span> <span class="nc">Print</span><span class="p">{</span>
    <span class="kt">int</span> <span class="n">n</span><span class="p">;</span>
    <span class="k">public</span><span class="o">:</span>
    <span class="n">Print</span><span class="p">()</span> <span class="o">:</span><span class="n">n</span><span class="p">(</span><span class="mi">0</span><span class="p">)</span> <span class="p">{}</span>
    <span class="kt">void</span> <span class="k">operator</span><span class="p">()(</span><span class="kt">int</span> <span class="n">v</span><span class="p">)</span>
    <span class="p">{</span>
        <span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="n">v</span> <span class="o">&lt;&lt;</span> <span class="s">" "</span><span class="p">;</span>
        <span class="n">n</span><span class="o">++</span><span class="p">;</span>
    <span class="p">}</span>
    <span class="kt">int</span> <span class="n">Count</span><span class="p">()</span> <span class="p">{</span> <span class="k">return</span> <span class="n">n</span><span class="p">;}</span>
<span class="p">};</span>
</code></pre></div></div>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="kt">int</span> <span class="n">values</span><span class="p">[]</span> <span class="o">=</span> <span class="p">{</span><span class="mi">1</span><span class="p">,</span><span class="mi">2</span><span class="p">,</span><span class="mi">3</span><span class="p">,</span><span class="mi">4</span><span class="p">,</span><span class="mi">5</span><span class="p">};</span>
<span class="n">std</span><span class="o">::</span><span class="n">vector</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">v</span> <span class="p">(</span><span class="n">values</span><span class="p">,</span> <span class="n">values</span> <span class="o">+</span> <span class="mi">5</span><span class="p">);</span>
<span class="n">Print</span> <span class="n">p</span> <span class="o">=</span> <span class="n">for_each</span><span class="p">(</span><span class="n">v</span><span class="p">.</span><span class="n">begin</span><span class="p">(),</span><span class="n">v</span><span class="p">.</span><span class="n">end</span><span class="p">(),</span> <span class="n">Print</span><span class="p">());</span> <span class="c1">//1 2 3 4 5
</span><span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="s">"</span><span class="se">\n</span><span class="s">Count of digits: "</span> <span class="o">&lt;&lt;</span> <span class="n">std</span><span class="o">::</span><span class="n">to_string</span><span class="p">(</span><span class="n">p</span><span class="p">.</span><span class="n">Count</span><span class="p">());</span>    
</code></pre></div></div>

<p>The class Print contains the function operator (). A local variable n has also been defined. The value of the variable is used in the function and will be incremented. There is also a second function Count defined, which returns the value n.</p>

<p>The call to the constructor of Print creates an instance of this class. That instance is passed as a function to for_each() and not as a pointer to a function. Therefore calls to Print inside for_each() can be inlined and run more efficiently. Another advantage of using function objects is that local variables can be used, which allows a higher flexibility. This is not possible when using pointers to a function.</p>

<p>Binary functors that return a boolean value are called binary predicates or comparitors or comparison functions. Unary functors that return a boolean value are called unary predicates. Either variety of functor that returns a boolean value may be referred to simply as a predicate function.</p>

<h1 id="common-c-features">Common C++ Features</h1>

<h2 id="smart-pointers">Smart Pointers</h2>
<p>In C++ there is no garbage collector, as known from Java. For this reason, C++ uses smart pointers to manage the resources. A smart pointer is a class that wraps a ‘raw’ C++ pointer, to manage the lifetime of the object being pointed to. It prevents most situations of memory leaks by making the memory deallocation automatic. More generally, smart pointers make object destruction automatic: an object controlled by a smart pointer is automatically destroyed (finalized and then deallocated) when the last (or only) owner of an object is destroyed, for example because the owner is a local variable, and execution leaves the variable’s scope. Smart pointers also eliminate dangling pointers by postponing destruction until an object is no longer in use. C++ provides two different smart pointers.</p>

<p><strong>Unique Pointer</strong>
A unique pointer takes over ownership of the object assigned to it. This means that two unique pointers can never refer to the same object. Note that if a pointer is passed to the unique pointer on an already existing object, the property of the object is transferred to the unique pointer and therefore the object must not be deleted using its original pointer.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">unique_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p1</span> <span class="p">(</span><span class="k">new</span> <span class="kt">int</span><span class="p">(</span><span class="mi">5</span><span class="p">));</span>
<span class="c1">//std::unique_ptr&lt;int&gt; p2 = p1; //Compile error
</span><span class="n">std</span><span class="o">::</span><span class="n">unique_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p3</span> <span class="o">=</span><span class="n">std</span><span class="o">::</span><span class="n">move</span><span class="p">(</span><span class="n">p1</span><span class="p">);</span>
<span class="c1">//Transfers ownership
//p3 now owns the memory and p1 is set to nullptr
</span><span class="n">std</span><span class="o">::</span><span class="n">unique_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p4</span> <span class="p">(</span><span class="k">new</span> <span class="kt">int</span><span class="p">(</span><span class="mi">7</span><span class="p">));</span>
    
<span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="o">*</span><span class="n">p4</span><span class="p">;</span> <span class="c1">//7
</span>    
<span class="n">p3</span><span class="p">.</span><span class="n">reset</span><span class="p">();</span> <span class="c1">//Destroys object, set to nullptr
</span><span class="n">p1</span><span class="p">.</span><span class="n">reset</span><span class="p">();</span> <span class="c1">//Does nothing
</span>    
<span class="n">p4</span><span class="p">.</span><span class="n">reset</span><span class="p">(</span><span class="k">new</span> <span class="kt">int</span><span class="p">(</span><span class="mi">8</span><span class="p">));</span>
    
<span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="o">*</span><span class="n">p4</span><span class="p">;</span> <span class="c1">//8
</span></code></pre></div></div>

<p>At the beginning a unique pointer (p1) is being created. It allocates one integer and initializes it with value 5. A second pointer is being generated and p1 is assigned to it. That is not possible, because an object can never be owned by two unique pointers. But you can move the ownership from p1 to a new unique pointer p3 with the function move. If an existing unique pointer (p4) is to refer to another new object, use the member function reset (new object) of unique pointer. reset () then takes over ownership of the new object and then destroys the old, previous object. If reset () is called without argument, the previous object will be deleted and the unique pointer will no longer contain an object reference.</p>

<p><strong>Shared Pointer</strong>
A shared pointer is a container for a raw pointer. It maintains reference counting ownership of its contained pointer in cooperation with all copies of the shared pointer. An object referenced by the contained raw pointer will be destroyed when and only when all copies of the shared pointer have been destroyed.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">shared_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p0</span> <span class="p">(</span><span class="k">new</span> <span class="kt">int</span><span class="p">(</span><span class="mi">5</span><span class="p">));</span>
<span class="n">std</span><span class="o">::</span><span class="n">shared_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p1</span> <span class="p">(</span><span class="k">new</span> <span class="kt">int</span><span class="p">(</span><span class="mi">7</span><span class="p">));</span>
<span class="n">std</span><span class="o">::</span><span class="n">shared_ptr</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">p2</span> <span class="o">=</span> <span class="n">p1</span><span class="p">;</span> <span class="c1">//Both now own the memory
</span>    
<span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="n">p2</span><span class="p">.</span><span class="n">use_count</span><span class="p">();</span> <span class="c1">// 2
</span>    
<span class="n">p1</span><span class="p">.</span><span class="n">reset</span><span class="p">();</span> <span class="c1">//Memory still exists, due to p2
</span>    
<span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="n">p2</span><span class="p">.</span><span class="n">use_count</span><span class="p">();</span> <span class="c1">// 1
</span>    
<span class="n">p2</span><span class="p">.</span><span class="n">reset</span><span class="p">()</span>
<span class="c1">//Destroys the object, since no one else owns the memory
</span>    
<span class="n">std</span><span class="o">::</span><span class="n">cout</span> <span class="o">&lt;&lt;</span> <span class="n">p2</span><span class="p">.</span><span class="n">use_count</span><span class="p">();</span> <span class="c1">// 0
</span></code></pre></div></div>
<p>Two shared pointers are being created. Another shared pointer is being created which also refers to the same object as p1. If you then check the reference count it results 2. Afterwards reset p1 and the reference count result 1 because p2 still refers to the object. If you also reset p2 the object will be destroyed because no one else owns the memory.</p>

<p>There is also a third pointer called “weak pointer” in C++. A weak pointer is a container for a raw pointer. It is created as a copy of a shared pointer. The existence or destruction of weak pointer copies of a shared pointer have no effect on the shared pointer or its other copies. After all copies of a shared pointer have been destroyed, all weak pointer copies become empty. A weak pointer is mainly used when you need to access objects that may have been deleted in the meantime for some reason. While the shared pointer offers a powerful interface, the weak pointer is not considered as a smart pointer at all. Finally, it does not allow transparent access to the resource. Although it is possible to share a resource with it, the weak pointer cannot own it, because in fact it only borrows the resource from a shared pointer. It does not change the reference counter.</p>

<p>For more information about smart pointers see: <a href="http://en.cppreference.com/w/cpp/memory">http://en.cppreference.com/w/cpp/memory</a></p>

<h2 id="lambda-expressions">Lambda Expressions</h2>

<p>Lambda expressions are not a new concept. They have been introduced in C++ 11, but see some changes in C++ 17. In C++, Lambda expressions look like this:  <code class="highlighter-rouge">[ captures ] ( params ) -&gt; ret { body }</code></p>

<p>The captures in the square brackets are used to pass variables into the function. With this you can define any variable of the outer scope to be accessible in the context of the Lambda expression. They can either be captured by value or by reference. It is also possible to capture the current object by passing the “this”- Pointer into the capture list. In the params list, the possible parameters are defined, just like in any other function. After the arrow you can define the return type, but this is optional since the return type is being deducted.</p>

<p>Prior to C++ 17 it was only possible to pass “this” by reference. That could be problematic, especially if the context of asynchronous callbacks, that require an object to be available, potentially past its lifetime. With C++ 17 it is now possible to pass “this” by value.</p>

<p>Another change is that Lambdas can now be constexpr. That way they can now be used in places that require compile-time evaluation like for example array-size specifiers.</p>

<h1 id="c17-features">C++17 Features</h1>

<h2 id="splicing-for-maps-and-sets">Splicing for maps and sets</h2>

<p>Question: How can we simple move elements from one map to another? 
In the old ISO Standard there was an opportunity to move elements from one map to another. You have to pick the element, put it into a new map and afterwards delete it from the old map. But the heap allocations and deallocations required to insert a new node and erase an old one are very expensive and can create an overhead. Yet another problem is that the key type of maps is const. This means that it cannot be changed. But how else can we move elements from a map to another?</p>

<p>The problem is solved with a new functionality released with C++17. 
There is a new function extract which unlinks the selected node from the container (performing the same balancing actions as erase). The extract function has the same overloads as the single parameter erase function: one that takes an iterator and one that takes a key type. They return an implementation-defined type which we refer to as the node handle. The node handle can be thought of as a special type of container which holds the node while in transit. It contains a copy of the allocator of the container. This is necessary so that the node handle can survive the container. Note that extracting a node naturally invalidates all iterators to it (since it is no longer an element of the container). Extracting a node from a map of any type invalidates pointers and references to it. This does not occur for sets.</p>

<p>There is also a new overload of insert that takes a node handle and inserts the node directly, without copying or moving it. Inserting a node into a map of any type invalidates all pointers and references to it. For sets this does not occur.</p>

<p>In C++17 there is as well a merge operation which takes a non-const reference to the container type and attempts to insert each node in the source container. Merging a container will remove from the source all the elements that can be inserted successfully, and (for containers where the insert may fail) leave the remaining elements in the source. This is very important—none of the operations we propose ever lose elements.</p>

<p><strong>Moving elements from one map to another</strong></p>

<p>We have moved elements of src into dst without any heap allocation or deallocation, and without constructing, destroying or losing any elements. The third insert failed, returning the usual insert return values and the orphaned node.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">map</span><span class="o">&lt;</span><span class="kt">int</span><span class="p">,</span> <span class="n">std</span><span class="o">::</span><span class="n">string</span><span class="o">&gt;</span> <span class="n">src</span><span class="p">;</span>
<span class="n">std</span><span class="o">::</span><span class="n">map</span><span class="o">&lt;</span><span class="kt">int</span><span class="p">,</span> <span class="n">std</span><span class="o">::</span><span class="n">string</span><span class="o">&gt;</span> <span class="n">dst</span> <span class="mi">3</span><span class="p">;</span>
    
<span class="n">src</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span><span class="s">"one"</span><span class="p">);</span>
<span class="n">src</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">2</span><span class="p">,</span><span class="s">"two"</span><span class="p">);</span>
<span class="n">src</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">3</span><span class="p">,</span><span class="s">"Digit 3"</span><span class="p">);</span>
    
<span class="n">dst</span><span class="p">.</span><span class="n">insert</span><span class="p">(</span><span class="n">src</span><span class="p">.</span><span class="n">extract</span><span class="p">(</span><span class="n">src</span><span class="p">.</span><span class="n">find</span><span class="p">(</span><span class="mi">1</span><span class="p">)));</span> <span class="c1">// Iterator version.
</span><span class="n">dst</span><span class="p">.</span><span class="n">insert</span><span class="p">(</span><span class="n">src</span><span class="p">.</span><span class="n">extract</span><span class="p">(</span><span class="mi">2</span><span class="p">));</span> <span class="c1">// Key type version.
</span><span class="k">auto</span> <span class="n">r</span> <span class="o">=</span> <span class="n">dst</span><span class="p">.</span><span class="n">insert</span><span class="p">(</span><span class="n">src</span><span class="p">.</span><span class="n">extract</span><span class="p">(</span><span class="mi">3</span><span class="p">));</span> <span class="c1">// Key type version.
</span>    
<span class="c1">// src == {}
// dst == {“one”, “two”, “three”}
// r.position == dst.begin() + 2
// r.inserted == false
// r.node == “Digit 3”
</span></code></pre></div></div>

<p><strong>Inserting an entire set</strong></p>

<p>The element “5” cannot be moved to the new set, since the same entry already exists.</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">set</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">src</span><span class="p">{</span><span class="mi">1</span><span class="p">,</span> <span class="mi">3</span><span class="p">,</span> <span class="mi">5</span><span class="p">};</span>
<span class="n">std</span><span class="o">::</span><span class="n">set</span><span class="o">&lt;</span><span class="kt">int</span><span class="o">&gt;</span> <span class="n">dst</span><span class="p">{</span><span class="mi">2</span><span class="p">,</span> <span class="mi">4</span><span class="p">,</span> <span class="mi">5</span><span class="p">};</span>
    
<span class="n">dst</span><span class="p">.</span><span class="n">merge</span><span class="p">(</span><span class="n">src</span><span class="p">);</span>   <span class="c1">// Merge src into dst.
</span>    
<span class="c1">// src == {5}
// dst == {1, 2, 3, 4, 5}
</span></code></pre></div></div>

<p><strong>Surviving the death of the container</strong></p>

<p>The node handle does not depend on the allocator instance in the container, so it is self- contained and can outlive the container. This makes possible things like very efficient factories for elements:</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">auto</span> <span class="n">new_record</span><span class="p">(){</span>
    
    <span class="n">std</span><span class="o">::</span><span class="n">set</span><span class="o">&lt;</span><span class="n">std</span><span class="o">::</span><span class="n">string</span><span class="o">&gt;</span> <span class="n">myset</span><span class="p">;</span>
    
    <span class="n">myset</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="s">"first"</span><span class="p">);</span>
    <span class="n">myset</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="s">"second"</span><span class="p">);</span>
    
    <span class="k">return</span> <span class="n">myset</span><span class="p">.</span><span class="n">extract</span><span class="p">(</span><span class="n">myset</span><span class="p">.</span><span class="n">begin</span><span class="p">());</span>
<span class="p">}</span>
<span class="n">myset2</span><span class="p">.</span><span class="n">insert</span><span class="p">(</span><span class="n">new_record</span><span class="p">());</span>
</code></pre></div></div>
<p><strong>Changing the key of a map element</strong></p>

<p>This is a very useful operation that is not possible today without deleting the element and constructing a new one. While doing this with a node handle does require the insertion and tree balancing overhead, it does not cause any memory allocation or deallocation.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">map</span><span class="o">&lt;</span><span class="kt">int</span><span class="p">,</span> <span class="n">std</span><span class="o">::</span><span class="n">string</span><span class="o">&gt;</span> <span class="n">m</span><span class="p">;</span>
    
<span class="n">m</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span><span class="s">"bike"</span><span class="p">);</span>
<span class="n">m</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">2</span><span class="p">,</span><span class="s">"car"</span><span class="p">);</span>
<span class="n">m</span><span class="p">.</span><span class="n">emplace</span><span class="p">(</span><span class="mi">3</span><span class="p">,</span><span class="s">"bus"</span><span class="p">);</span>
    
<span class="k">auto</span> <span class="n">nh</span> <span class="o">=</span> <span class="n">m</span><span class="p">.</span><span class="n">extract</span><span class="p">(</span><span class="mi">2</span><span class="p">);</span>
<span class="n">nh</span><span class="p">.</span><span class="n">key</span> <span class="o">=</span> <span class="mi">4</span><span class="p">;</span>
<span class="n">m</span><span class="p">.</span><span class="n">insert</span><span class="p">(</span><span class="n">move</span><span class="p">(</span><span class="n">nh</span><span class="p">));</span>
<span class="c1">//{1,”bike”}, {3,”bus”}, {4,”car”}
</span></code></pre></div></div>
<h2 id="selection-statements-with-initializers">Selection statements with initializers</h2>

<p>Another interesting feature in C++17 are selection statements with initializers. With this feature, if statements can now instantiate variables just like for loops.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">if</span> <span class="p">(</span><span class="n">init_statement</span><span class="p">;</span> <span class="n">condition</span><span class="p">)</span> <span class="p">{</span>
         <span class="c1">//body
</span><span class="p">}</span>
</code></pre></div></div>
<p>While this may seem just like a nice feature for keeping your code short, it is also useful for controlling the scope of your variables. Imagine the following situation where you must deal with locks:</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="p">{</span>
        <span class="c1">//critical path
</span>        <span class="n">std</span><span class="o">::</span><span class="n">loack_guard</span><span class="o">&lt;</span><span class="n">std</span><span class="o">::</span><span class="n">mutex</span><span class="o">&gt;</span> <span class="n">lock</span><span class="p">(</span><span class="n">mx</span><span class="p">);</span>
        <span class="k">if</span> <span class="p">(</span><span class="n">v</span><span class="p">.</span><span class="n">empty</span><span class="p">())</span> <span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">val</span><span class="p">);</span>
<span class="p">}</span>
<span class="c1">//not critical
</span></code></pre></div></div>

<p>In this example, we only need to hold the lock in the critical path, and want it to be out of scope in the non-critical path. To control its scope, we must put more brackets around the critical path, which adds another level of indentation and is far less readable.  With C++17, we can rewrite the code above using selection statements with initializers:</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">if</span> <span class="p">(</span><span class="n">std</span><span class="o">::</span><span class="n">lock_guard</span><span class="o">&lt;</span><span class="n">std</span><span class="o">::</span><span class="n">mutex</span><span class="o">&gt;</span> <span class="n">lk</span><span class="p">(</span><span class="n">mx</span><span class="p">);</span> <span class="n">v</span><span class="p">.</span><span class="n">empty</span><span class="p">())</span> <span class="p">{</span>
         <span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">val</span><span class="p">)</span><span class="n">M</span>
         <span class="c1">//critical path
</span><span class="p">}</span>
<span class="c1">//not critical
</span></code></pre></div></div>

<p>A variable initialized like this is only visible in the if-statement and all branches it could take from there. Figure X clarifies the scoping rules for this feature. Selection statements with initializers work for if-statements as well as for switch-cases.</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">if</span> <span class="p">(</span><span class="kt">int</span> <span class="n">x</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span> <span class="n">condition</span><span class="p">)</span> <span class="p">{</span>
         <span class="c1">//x is in scop
</span><span class="p">}</span>
<span class="k">else</span> <span class="k">if</span> <span class="p">(</span><span class="kt">int</span> <span class="n">y</span> <span class="o">=</span> <span class="mi">0</span><span class="p">;</span> <span class="n">condition</span><span class="p">)</span> <span class="p">{</span>
         <span class="c1">//x and y are in scope
</span><span class="p">}</span>
<span class="k">else</span> <span class="p">{</span>
         <span class="c1">//x and y are in scope
</span><span class="p">}</span>
</code></pre></div></div>

<h2 id="fold-expressions">Fold Expressions</h2>

<p>Writing template functions with an undefined number of arguments (so called variadic functions) could get verbose prior to C++17. Let’s take the following example: We want to write a function that computes a sum over an undefined number of arguments. To do that, we have to define a separate function for each edge case. Even in this simple example, we need at least one function for no parameters and one for a call with n parameters. As you can see in the code below, this produces unnecessary overhead.</p>

<table>
  <thead>
    <tr>
      <th>Expression</th>
      <th>Expansion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>(… op pack)</td>
      <td>((pack1 op pack2) op …) op packN</td>
    </tr>
    <tr>
      <td>(pack op …)</td>
      <td>pack1 op (… op (packN-1 op packN))</td>
    </tr>
    <tr>
      <td>(pack … op init)</td>
      <td>pack1 op (… op (packN-1 op (packN op init)))</td>
    </tr>
    <tr>
      <td>(init … op pack)</td>
      <td>(((init op pack1) op pack2) op …) op packN </td>
    </tr>
  </tbody>
</table>

<p>C++17 introduces fold expressions, which allow you perform a parameter pack reduction over a binary operator:</p>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">auto</span> <span class="nf">sum</span><span class="p">()</span> <span class="p">{</span>
         <span class="k">return</span> <span class="mi">0</span><span class="p">;</span>
<span class="p">}</span>
<span class="k">template</span> <span class="o">&lt;</span><span class="k">typename</span> <span class="n">T0</span><span class="p">,</span> <span class="k">typename</span><span class="p">...</span> <span class="n">Tn</span><span class="o">&gt;</span>
<span class="k">auto</span> <span class="n">sum</span><span class="p">(</span><span class="n">T0</span> <span class="n">first</span><span class="p">,</span> <span class="n">Tn</span><span class="p">...</span> <span class="n">rest</span><span class="p">)</span> <span class="p">{</span>
         <span class="k">return</span> <span class="n">first</span> <span class="o">+</span> <span class="n">sum</span><span class="p">(</span><span class="n">rest</span><span class="p">...);</span>
<span class="p">}</span>
</code></pre></div></div>

<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">template</span> <span class="o">&lt;</span><span class="k">typename</span><span class="p">...</span> <span class="n">Tn</span><span class="o">&gt;</span>
<span class="k">auto</span> <span class="n">sum</span><span class="p">(</span><span class="n">Tn</span><span class="p">...</span> <span class="n">Tn</span><span class="p">)</span> <span class="p">{</span>
         <span class="k">return</span> <span class="p">(</span><span class="n">Tn</span> <span class="o">+</span> <span class="p">...</span> <span class="o">+</span> <span class="mi">0</span><span class="p">);</span>
<span class="p">}</span>
</code></pre></div></div>
<p>The code above is called a binary right fold over the + operator. The rules that define the unfolding process and the legal binary operators are stated here: <a href="http://en.cppreference.com/w/cpp/language/fold">http://en.cppreference.com/w/cpp/language/fold</a></p>

<p>Let’s say we call the function with sum (1, 4, 5, 8). Following the rules, the parameter pack would then unfold like this:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code>				<span class="mi">1</span> <span class="o">+</span> <span class="p">(</span><span class="mi">4</span> <span class="o">+</span> <span class="p">(</span> <span class="mi">5</span> <span class="o">+</span> <span class="p">(</span><span class="mi">8</span> <span class="o">+</span> <span class="mi">0</span><span class="p">)))</span>
</code></pre></div></div>
<p>Similarly, if you have a unary right fold over the comma separator in the form of</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code>				<span class="p">(</span><span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">args</span><span class="p">),</span> <span class="p">...)</span>
</code></pre></div></div>
<p>it would expand as</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code>	<span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">args</span><span class="p">[</span><span class="mi">0</span><span class="p">]),</span> <span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">args</span><span class="p">[</span><span class="mi">1</span><span class="p">]),</span> <span class="p">...,</span> <span class="n">v</span><span class="p">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">args</span><span class="p">[</span><span class="n">N</span><span class="o">-</span><span class="mi">1</span><span class="p">]);</span>
</code></pre></div></div>

<h2 id="structured-bindings">Structured bindings</h2>

<p>Until C++17, if you wanted to unpack a structure like a tuple and bind the contents to specific variables, you had to define all variables first and then use tie to bind them.</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">tuple</span><span class="o">&lt;</span><span class="kt">int</span><span class="p">,</span> <span class="kt">int</span><span class="p">,</span> <span class="kt">int</span><span class="o">&gt;</span><span class="n">t</span> <span class="o">=</span> <span class="n">std</span><span class="o">::</span><span class="n">make_tuple</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span> <span class="mi">5</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
<span class="kt">int</span> <span class="n">first</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">second</span><span class="p">;</span>
<span class="kt">int</span> <span class="n">third</span><span class="p">;</span>
<span class="n">std</span><span class="o">::</span><span class="n">tie</span><span class="p">(</span><span class="n">first</span><span class="p">,</span> <span class="n">second</span><span class="p">,</span> <span class="n">third</span><span class="p">);</span>
</code></pre></div></div>
<p>This syntax has many problems and is extremely verbose and prone to errors. Not only makes the definition of every variable your code extremely lengthy, you also must specify every type where it could be easily deduced. If you falsely use a variable in the tie twice like std::tie(first, first, third) you would also get no error. Another disadvantage of std::tie is that you are not able to get the value by reference (or a const value). If you wanted to achieve this, you had to explicitly get the value out of the array by reference, like so:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">auto</span><span class="o">&amp;</span> <span class="n">first</span> <span class="o">=</span> <span class="n">std</span><span class="o">::</span><span class="n">get</span><span class="o">&lt;</span><span class="mi">0</span><span class="o">&gt;</span><span class="p">(</span><span class="n">t</span><span class="p">)</span>
</code></pre></div></div>
<p>To address these problems, C++ 17 introduces a new way to unpack expressions like tuples, structs or even classes. This feature is called structured bindings and allows you to unpack the tuple from above:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">tuple</span><span class="o">&lt;</span><span class="kt">int</span><span class="p">,</span> <span class="kt">int</span><span class="p">,</span> <span class="kt">int</span><span class="o">&gt;</span> <span class="n">t</span> <span class="o">=</span> <span class="n">std</span><span class="o">::</span><span class="n">make_tuple</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span> <span class="mi">5</span><span class="p">,</span> <span class="mi">10</span><span class="p">);</span>
<span class="k">auto</span><span class="p">[</span><span class="n">first</span><span class="p">,</span> <span class="n">second</span><span class="p">,</span> <span class="n">third</span><span class="p">]</span> <span class="o">=</span> <span class="n">t</span><span class="p">;</span>
<span class="k">auto</span><span class="o">&amp;</span><span class="p">[</span><span class="n">first</span><span class="p">,</span> <span class="n">second</span><span class="p">,</span> <span class="n">third</span><span class="p">]</span> <span class="o">=</span> <span class="n">t</span><span class="p">;</span>
<span class="k">auto</span> <span class="k">const</span><span class="p">[</span><span class="n">first</span><span class="p">,</span> <span class="n">second</span><span class="p">,</span> <span class="n">third</span><span class="p">]</span> <span class="o">=</span> <span class="n">t</span><span class="p">;</span>
</code></pre></div></div>
<p>With this, the contents of the tuple are bound to the respective variables in the auto and their type is deduced following the auto deduction rules. <a href="http://en.cppreference.com/w/cpp/language/template_argument_deduction#Other_contexts">(Template argument deduction)</a> As the example above shows, you are now able to easily bind the contents of a structure to variables, you do not have to define the variables first, you are not prone to typos and you even can get the values by reference or as constants.
This concept is particularly useful when dealing with maps as maps are by design a structure of two pairs. A simple update script for values in a map, where you update each value by a given function, could look like this:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="k">template</span> <span class="o">&lt;</span><span class="k">typename</span> <span class="n">Key</span><span class="p">,</span> <span class="k">typename</span> <span class="n">Value</span><span class="p">,</span> <span class="k">typename</span> <span class="n">f</span><span class="o">&gt;</span>
<span class="kt">void</span> <span class="n">update</span><span class="p">(</span><span class="n">std</span><span class="o">::</span><span class="n">map</span><span class="o">&lt;</span><span class="n">Key</span><span class="p">,</span> <span class="n">Value</span><span class="o">&gt;&amp;</span><span class="n">m</span><span class="p">,</span> <span class="n">F</span> <span class="n">f</span><span class="p">)</span> <span class="p">{</span>
         <span class="n">fpr</span><span class="p">(</span><span class="k">auto</span><span class="o">&amp;&amp;</span><span class="p">[</span><span class="n">key</span><span class="p">,</span> <span class="n">value</span><span class="p">]</span> <span class="o">:</span> <span class="n">m</span><span class="p">)</span>
         <span class="n">value</span> <span class="o">=</span> <span class="n">f</span><span class="p">(</span><span class="n">key</span><span class="p">);</span>
<span class="p">}</span>
</code></pre></div></div>

<h2 id="string-view">String view</h2>
<p>There are many situations where you must deal with strings, but never modify them. Consider the following function, where you only want the first three items of a string returned:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">string</span> <span class="n">first_3</span><span class="p">(</span><span class="n">std</span><span class="o">:</span><span class="n">string</span> <span class="k">const</span><span class="o">&amp;</span> <span class="n">s</span><span class="p">)</span> <span class="p">{</span> 
         <span class="k">if</span> <span class="p">(</span><span class="n">s</span><span class="p">.</span><span class="n">size</span><span class="p">()</span> <span class="o">&lt;</span> <span class="mi">3</span><span class="p">)</span> <span class="k">return</span> <span class="n">s</span><span class="p">;</span>     
         <span class="k">return</span> <span class="n">s</span><span class="p">.</span><span class="n">substr</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span> <span class="mi">2</span><span class="p">);</span> 
<span class="p">}</span>
</code></pre></div></div>
<p>This is a straight forward implementation, but it has its drawbacks. The command “substring” returns a copy of the given string with the provided length and copying a string is an expensive operation. In this case, it is not even needed to make a copy, since we do not modify the return value.</p>

<p>To tackle this problem, C++17 introduced so called string_views. They are defined as a non-owning view of a string and are therefore read only. They function much like normal strings and have most of the read only functions like find, size, copy. The big advantage is that the cost of copying string_views are cheap, because they are essentially a “pointer + size”. So, the equivalent – but much cheaper and faster - implementation of the above code would be:</p>
<div class="language-c++ highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="n">std</span><span class="o">::</span><span class="n">string_view</span> <span class="n">first_3</span><span class="p">(</span><span class="n">std</span><span class="o">:</span><span class="n">string_view</span> <span class="k">const</span><span class="o">&amp;</span> <span class="n">s</span><span class="p">)</span> <span class="p">{</span>
         <span class="k">if</span> <span class="p">(</span><span class="n">s</span><span class="p">.</span><span class="n">size</span><span class="p">()</span> <span class="o">&lt;</span> <span class="mi">3</span><span class="p">)</span> <span class="k">return</span> <span class="n">s</span><span class="p">;</span>
         <span class="k">return</span> <span class="n">s</span><span class="p">.</span><span class="n">substr</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span> <span class="mi">2</span><span class="p">);</span>
<span class="p">}</span>
</code></pre></div></div>

