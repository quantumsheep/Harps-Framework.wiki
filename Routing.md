<h1>Routing</h1>

<ul>
	<li><span style="font-size: 14px;">Configuration in /Config/Routes.php</span></li>
	<li><span style="font-size: 14px;">Use import : Harps/Core/Route</span></li>
</ul>
<hr>

<h3>Basic routing :</h3>

<p>In Harps, to define a new usable route you just need to give the uri and the callable/controller. Exemples:</p>

<p><span style="font-size: 14px;"><u>For controllers:</u></span></p><pre><code class="php">Route::get(&#39;/&#39;, &quot;Default@index&quot;);</code></pre>

<p>Here this will redirect to the index function in the DefaultController if we go to the base of the website. The controller is called like that : <span style="color: rgb(97, 189, 109);">ControllerName</span>@<span style="color: rgb(243, 121, 52);">StaticFunction</span>.</p>

<p>
	<br>
</p>

<p><span style="font-size: 14px;"><u>For callables (functions):</u></span></p><pre><code class="php">Route::get(&#39;/hello&#39;, function() {
    echo &quot;Hello world!&quot;;
});</code></pre>

<p>In this case if we go to the uri /hello, the function will be called and &quot;Hello world!&quot; will be displayed.</p>
<hr>

<p>
	<br>
</p>

<h3>HTTP Method Request :</h3>

<p>We have seen above how to use the Route::get() function, the fact is this fonction is usable only for the &quot;GET&quot; <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods" rel="noopener noreferrer" target="_blank">HTTP Method</a>, the functions have all the same name as the desired HTTP Method :</p><pre><code class="php">Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
Route::patch($uri, $callback);</code></pre>

<p>
	<br>
</p>

<p>They are also others useful functions :</p><pre><code class="php">Route::any($uri, $callback); // Autorize all HTTP methods to access this route
Route::match([&quot;post&quot;, &quot;get&quot;], $uri, $callback); // Autorize only given HTTP method(s)</code></pre>

<p>
	<br>
</p>

<p>Another function is the Route::group() function, you can use it to redirect multiple uris to the same callback :</p><pre><code class="php">Route::group([&quot;/document&quot; =&gt; &quot;GET&quot;, &quot;/doc&quot; =&gt; &quot;POST&quot;], $callback);</code></pre>

<p>
	<br>
</p>

<h3>Unknown Variables :</h3>

<p>The perfect routing system can&#39;t be done without unknown variables, they can be useful in a lot of situations, exemples :</p><pre><code class="php">Route::get(&#39;/user/{username}&#39;, function($username) {
    echo $username;
});

Route::get(&#39;/posts/{idpost}/comments/{idcomment}&#39;, function($idpost, $idcomment) {
    echo &quot;Comment &quot; . $idcomment . &quot; from the post &quot; . $idpost;
});</code></pre>

<p>So to use them, you need to put the unknown variable in braces and name it. If you use a callable callback the variables will be stored in order in the callable&#39;s arguments (Like above exemple).</p>

<p>
	<br>
</p>

<p>For Controllers, the first function&#39;s argument is the one who will receive the unknows variables in array as key for variable name and value for variable value. Exemple :</p><pre><code class="php">// The Route to access the Controller
Route::get(&#39;/user/{username}&#39;, &quot;Default@ViewUserProfil&quot;);
</code></pre><pre><code class="php">// The Controller in /App/Controllers/DefaultController.php
namespace App\Controllers;

use Harps\Controllers\Controller;

class DefaultController extends Controller
{
    public static function ViewUserProfil($request) {
        echo $request[&quot;username&quot;];
    }
}</code></pre>

<p>Imagine a request like http://mywebsite.com/user/john, in the above&#39;s case the output will be &quot;john&quot;, simple as that.</p>

<p>
	<br>
</p>

<h3><span style="font-size: 24px;">Constraints :</span></h3>

<p>You can define contraints for your unknown variables using the where() function, in this function you can define a Regex like :</p><pre><code class="php">Route::get(&#39;/posts/{id}&#39;, $callback)-&gt;where([&quot;id&quot; =&gt; &#39;[0-9]+&#39;]);</code></pre>

<p>In the where() function you set an array with the unknown variable as key and the Regex as value, in this case the Regex will be modified to &quot;/^[0-9]+$/&quot; to take all the input.</p>

<p>A constraint will block the route if the unknown variable doesn&#39;t match.</p>