Welcome to the 2016fallcp_hw wiki!

<pre>
content = open("2016fallcpb.txt").read()
result = content.splitlines()
for i in range(len(result)):
    print("<a href='https://s"+result[i]+".github.io/'>https://s"+result[i]+".github.io/</a>")
</pre>