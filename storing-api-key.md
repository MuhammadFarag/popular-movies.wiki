# Where and how to store the themoviedb.org API key

Storing a *secret* key in code doesn't feel like a bright idea especially when it will be . The question is where to
store that key and yet not to pushed to a public repo on GitHub. Here are the challenges involved:

- Which file to put the key in?
- For the Udacity reviewer to be able to review, the file should be pushed without the key with instructions on how
to add it?
- What is the best approach to TDD, again without refering to the key and have passing tests?
- What would be the application functionality if it starts and the key is not there?
