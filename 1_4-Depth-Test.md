# Enable Depth Test:

<pre>
glEnable(GL_DEPTH_TEST);
</pre>

# Meanwhile , we need to clear the depth buffer every loop

<pre>
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
</pre>