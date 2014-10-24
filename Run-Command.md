#Run Command

The run command function or `runcmd()` for short, is an easy way to send commands to the user's command line/terminal and to get text back from it. Please do not confuse it with the 80's hip-hop groun Run DMC.

* * *

##Sending

    <button id="myAdidas">Process your file forcefully</button>
    
    $("#myAdidas").click(function(){
      runcmd("pngquant", ["--force", "file.png"]);
    });

This sends a command that is equivalent to typing in the following into the terminal/command line yourself:

    pngquant --force file.png

* * *

##Retrieving

If you wanted to retrieve some text from a command line and put it on the page, it would look like this:

    <div id="itsTricky"></div>

    runcmd("node", ["--version"], function(data){
      $("#itsTricky").html("<pre>Node Version: " + data + "</pre>");
    });

The code that is sent to the command line is `node --version`. To which it responds with 'v0.10.30`. So the DOM gets updated to look like this now:

    <div id="itsTricky">
        <pre>Node Version: v0.10.30</pre>
    </div>