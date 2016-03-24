1. <b>Situation:</b> I had to develop architecture of a database for BankManager application;<br>
   <b>Task:</b> There are three main entities in database: debitors, credits and payments. Main question is<br>
   to make relations between debitors and payments;<br>
   <b>Action:</b> I decided to do next: credits references on debitors and payments references on credits, so there    are no relations between debitors and payments but we can easy get information about thoose entities;<br>
   <b>Result</b> The result is architecture which is working nice;<br>
2. <b>Situation:</b> I had to make system more logically;<br>
   <b>Task</b> There were no credits division by term which is not ok;<br>
   <b>Action:</b> I spent integration of new table into database - Types of credits<br>
   <b>Result:</b> Now credits are divided into three base groups: short-term(6 months), middle-term(24 months)<br>
   and long-term(120 months);<br>
3. <b>Situation:</b> I had to find right way to show different information on one form;<br>
   <b>Task:</b> It is wrong to use one dataGridView to show different data;<br>
   <b>Action:</b> The right approach is to create few userConstrols each with his own dataGridView and the use them on a main form<br>
   <b>Result:</b> Now our approach to show data is right;<br>
4. <b>Situation:</b> I had to apply comfortable approach to open new credits and pass payments;<br>
   <b>Task:</b> Main issue is how to show all available debitors/credits in modal forms;<br>
   <b>Action:</b> I decided to use dataGridView on each modal form to choose right entity for action;<br>
   <b>Result:</b> This approach is enough comfortable to make actions like open new credit and pass new payment;<br>
5. <b>Situation:</b> I had to develop authentification system for BankManager;<br>
   <b>Task:</b> Task is to ask for login and password each time application is opened;<br>
    <b>Action:</b> I decided to add new table to data base - Users where will be contained data about users.<br>
   Also was added login form and algorithm to calculate hash of password and look for it in data base;<br>
   <b>Result:</b> Application now have own authentification system;<br>

