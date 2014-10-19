There is no specific requirement of deployment. However I have cleaned much of the project files to retain the minimum project code and simplify the repo, so one may need to try his way through the setup.

## AES 256 Illegal Key Size??
However, to correctly set up AES256 functionality in your java compiler, you MUST follow the following:

[` Before proceeding make sure you have downloaded the jurisdiction policy for your respective Java platform from over here. Place the policy files in the {JDK_HOME}\jre\lib\security folder.`](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)

(adopted from [source](http://karanbalkar.com/2014/02/tutorial-76-implement-aes-256-encryptiondecryption-using-java/))