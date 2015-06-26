# Where and how to store the themoviedb.org API key

Storing a **secret** key in code doesn't feel like a bright idea especially when it will be . The question is where to
store that key and yet not to pushed to a public repo on GitHub. Here are the challenges involved:

#### Which file to put the key in?
This is a string and I believe it should be put in a string resource file. But not the default string resource file.
For the sake of this project, I have created *server-api-key.xml* to hold the key. I am considering creating another
xml file *server-api.xml* to hold the rest of server api configurations. The api key file once initially committed
will not be committed again with the actual key.
#### For the Udacity reviewer to be able to review, the file should be pushed without the key with instructions on how to add it?
For this to happen, I need to clean the clutter in the readme file and move it to wiki. Thus, *README.md* will only
hold information on how to run the project, the other information regarding project implementation will be part of
the project wiki.
#### What is the best approach to TDD, again without referring to the key and have passing tests?
I have created a stepping stone to test that the dummy api-key is retrieved from this file, which will be removed in
next commits where the actual key will be added. Also the test class now extends from *AndroidTestCase* instead of
*TestCase* as the former gives access to the context through *getContext()*  which the latter doesn't and thus
dosen't make it possible to access resources.
#### What would be the application functionality if it starts and the key is not there?
A dialogue may be displayed ot indicate that the key is not provided, or invalid, maybe has an input field where user
 may paste her or his key. Alternatively, it will process as usual, and in case of an unauthorized error from the
 server the behaviour above mentioned is performed.

#### Note on untracking files
In order to stop tracking a file on git, I have used the following command
>git update-index --assume-unchanged <filename>

In order to start track the file again
>git update-index --no-assume-unchanged <filename>