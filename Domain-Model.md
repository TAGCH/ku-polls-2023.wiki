## Domain Model
- Explanation:<br>
 > When the user votes, the method 'already_vote(username)' will check from the database. If it returns True, it means the user can vote and the method 'save_user(username)' in class 'Choice' will save the username in the database. Otherwise means the user cannot vote. Then can use 'search_vote(username)', it will show the choice that the user votes.

- Class Diagram: <br><br>
![Class Diagram](https://github.com/TAGCH/ku-polls/blob/main/Class_diagram/Iteration3_diagram.png)