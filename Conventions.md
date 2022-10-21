### Issue Creation <br>

Each issue begins with the codes of the team or topic that is the issue related to and then the number of the issue. <br/>

General formula is &lt;DEPARTMENT_NAME&gt;-&lt;ISSUE_NUMBER&gt;: &lt;ISSUE_NAME&gt; <br/>

Codes:
* GEN for general issues.
* FE for frontend related issues.
* BE for backend related issues.
* MOB for mobile related issues.
* MILX for milestone issues. X denotes the number of milestone.

Examples:<br/>
`GEN-21: Create a Wikipage for Conventions`<br/>
`BE-3: PostreSQL Integration to the application`<br/>
`GEN-7: Update the Communication Plan`<br/>

### Branch Naming <br/>

Let's say there is an issue named BE-13 (13th issue belonging to Backend team).<br/>
 Then the related branch name should be in this format: `feature/BE-13`.  First part indicates the purpose of the branch.<br/> It can be `test`, `bugfix`, `hotfix` and `feature`.<br/>
#### Definitions <br\>
 `feature` simply stands for the implementation of anything new. <br/>`bugfix` is used for fix of a bug (not too small). <br/>`hotfix` is again used for bugs, but this time you just change 1-2 line of codes.<br/> `test` stands for branches we opened for testing, they are not really important and probably won't be merged to master.<br/>

