The following is a list of classic go-to tips that I uncovered in the course of my development career. Before I had a GitHub account that I could access easily, I kept them in a text file, then on an internal wiki, and would refer to and share them as needed. 

As I re-read them, their utility seems suspect. As I have evolved as a developer, keeping some of these around may seem quaint. And, yet, they were still of use at one time or another, to solve one obscure little problem that it took scouring blog posts to come to. So, I would still like to keep them around on the rare chance that they may be of use to someone else.

  
# Unix
## Command Line
### Finding files within a range
    touch -t yyyymmddHHMM range_start  
    touch -t yyyymmddHHMM range_end  
    find . -type f -newer range_start ! -newer range_end  
  
### Hex dumps (and back again)
#### xxd
The following command will create a hexdump of \<file\>:
  
    xxd <file>
Most importantly, this command will take a rough hexdump and write it into a binary file:  

    xxd -r -p <dump> <output>  
A good example of this might be to take a hex dump like this:  

    0000000: 74 78 69 73 20 69 73 20 61 20 74 65 73 74 21 0a  
or:  

    0000000 74 78 69 73 20 69 73 20 61 20 74 65 73 74 21 0a  
or even:   

    74 78 69 73 20 69 73 20 61 20 74 65 73 74 21 0a  
written into a file called testxxd.txt (for example), and using the reverse mode on xxd:  

    xd -r -p testxxd.txt testxxd.out  
to produce a file with this output:  

    this is a test!  
  
### Performing byte manipulation of files
    dd if=<infile> of=<outfile> bs=<blocksize> skip=<blocks to skip> count=<blocks to output>  
  
### Sending files from a find into a tar file
    find . <qualifiers> | xargs tar rvf "<tarfile>"  
Optionally:  

    find . <qualifiers> | xargs tar rvf "<tarfile>" | rm -fv  
  
### Renaming files via find
I had the case where I wanted to select among different versions of a particular file, each of which was suffixed with some unique token and the version number. I then wanted to rip through a directory structure, with a selected version in-hand and strip the token/version from the files, thereby making them usable by the system. I came to the following line, which was used in a shell script (minimized to strip project details away):
  
    find ${theDirectory} -type f -name "*.<token>.${theVersion}" -exec sh -c "mv {} \`echo {} | sed -e 's/.<token>.${theVersion}//'\`" \;  
  
### Generating random values for file names, etc
The /dev/random device is a reasonable source of random tokens for use with temporary file names, etc.:
  
    od -An -N<number of bytes for token> -x /dev/random | sed 's/\s//g'  
  
  
## Tools
###  vi
#### Interactive search/replace
Simply:  

    %s/<old>/<new>/gc  
  
## Connectivity
###  vnc
#### Connecting to server via vnc
Start the VNC server with:  

    vncserver  
Attempt a connect with:  

    vncviewer <host>:<display_#>  
If the display looks incredibly stripped down and unusable, start by quitting the server:  

    vncserver -kill :<display_#>  
Edit the xstartup file and ensure the following two lines are uncommented:  

    unset SESSION_MANAGER  
    exec /etc/X11/xinit/xinitrc  
Restart the server:  

    vncserver  
  
## Shell Scripting
###  Executing an action when a shell script finishes
Use trap. For example:  

    trap '<some command>' <signal>  
  
###  Locking a script execution to a single instance
Use the creation of a director as a signal that another instance of the script is running. For example:  
```
 # Lock  
 lockDirection=/tmp/${scriptName}.lock  
 if mkdir ${lockDirector} 2> /dev/null ; then  
    
  # Register a trap for when the script finishes, to remove the directory  
  trap 'rm -rf "${lockDirectory}"' 0  
 else  
   echo "WARN: Another instance is running on lock \"${lockDirectory}\"."  
   exit 1  
 fi  
```
This is, of course, not 100% reliable, but has been good enough for past purposes.  
  
###  Moving unlocked files
Use lsof to find open file handles. For example: 
``` 
 # For each file, see if it's open. If not, move it to the output folder  
 for inputFile in ${inputfiles}  
 do  
  if ! lsof "${inputFile}" > /dev/null 2>&1 ; then  
    # ... code that performs the copy/move ...  
  fi  
 done  
```
  
# Java
## Tricks
###  Replacing invalid XML characters
    private static final Pattern INVALID_CHARACTERS_PATTERN = Pattern.compile("[^\u0001-\uD7FF\uE000-\uFFFD\uD800\uDC00-uDBFF\uDFFF]");  
    private static final Pattern INVALID_CHARACTERS_PATTERN_2 = Pattern.compile("[^\u0020-\uD7FF\uE000-\uFFFD\uD800\uDC00-uDBFF\uDFFF]");  
  
## Unit Testing
###  Mockito
#### Sophisticated stubbing functionality
Most of the time, stubbing functionality with Mockito is fairly simple and falls along the lines of:  

    when(obj.method(args)).thenReturn(value);  
Sometimes, however, it is necessary to perform some more sophisticated stubbing functionality, such as taking an argument and setting something on it, or calculating another value based on the argument. Here's where an anonymous Answer comes to the rescue: 
``` 
 when(obj.method(args)).then(new Answer<T>() {  
  @Override  
  public T answer(InvocationOnMock invocation) throws Throwable {  
   Object[] args = invocation.getArguments();  
   T value = ...; // do something with the arguments to produce a value of type T  
   return value;  
  }  
});  
```
Likewise, there are situations, particularly with void methods, where you have to switch up the syntax, as the stubbing functionality above does not support void return methods:  
```
 doThrow(exceptionclass).when(obj).method(args);  
   
 doAnswer(new Answer() {  
  @Override  
  public Object answer(InvocationOnMock invocation) throws Throwable {  
    Object[] args = invocation.getArguments();  
    // manipulate the arguments as desired  
    return null;  
  }  
 });  
```

## Debugging
###  Taking a heap dump
    jmap -dump:format=b,file=<dumpfile>.hprof <pid>  
  
###  Showing running threads
Either:  

    ps -eL | grep <pid>  
to show child ids, then:  

    jstack -l <child pid>  
Or, to show all:  

    jstack <pid>  
  
###  Show running processes
    jps -v  
  
###  Show object instances and size
Either:  

    jmap -histo <pid>  
Or:  

    jmap -histo:live  
  
# Grails
## Running
###  Running for remote debug
To start Grails with a connector listing on (by default) 5005:  

    grails -debug [<environment>] <command> [-https] [-noreloading]  
  
# Web Services
## Using cURL
POST:  

    curl -i -H "Accept: <application_type>" -X POST -d "param1=value1" <url>  
POST with content from a file:  

    curl -i -H "Accept: <application_type>" -X POST -d @<filename> <url>  
PUT:  

    curl -i -H "Accept: <application_type>" -X PUT -d "param1=value1" <url>  
GET (is the default operation):  

    curl -i -H "Accept: <application_type>" <url>  
    curl -i -H "Accept: <application_type>" <url>?param1=value1  
DELETE:  

    curl -i -H "Accept: <application_type>" -X DELETE <url>  
Using POST to PUT (if PUT is not supported):  

    curl -i -H "Accept: <application_type>" -H "X-HTTP-Method-Override: PUT" -X POST -d "param1=value1" <url>  
Using POST to DELETE (if DELETE is not supported):  

    curl -i -H "Accept: <application_type>" -H "X-HTTP-Method-Override: DELETE" -X POST -d "param1=value1" <url>  
Typical application types for Accept header:  

    application/json  
    application/xml  
  
# SSL
## Capture a server certificate
In order to set up a truststore for a server with a self-signed certificate, I first had to get the necessary portion of the certificate. Here's what I found:  

    echo -n | openssl s_client -connect <host>:<port> | set -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > <cert_name>.cert  
In the case of a bi-directional SSL connection, where it was expecting a client certificate:  

    echo -n | openssl s_client -connect <host>:<port> -client <path_to_client_cert> | set -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > <cert_name>.cert  
It should be noted that the client certificate noted above should be in the PEM format. In my case, I only had a certificate in PCKS12 format, and had to first export it to PEM format:  

    openssl pkcs12 -in <path_to_pkcs12_cert> -out <path_to_pem_cert>  
  
# Version Control
## Subversion
###  Dead-simple merge from trunk to branch (and vice-versa)
Identify the range of revision numberes to include in the merge. Change to the working direction of the branch. Issue: 
 
    svn merge --dry-run -r <starting_revision>:<ending_revision> https://<path_to_hosted_trunk>  
This should give a dry run of what changes will be merged into the working directory of the branch. If satisfied, remove --dry-run and the changed will be added to the working branch files. Commit them as appropriate.  
  
