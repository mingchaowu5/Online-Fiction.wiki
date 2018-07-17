## Class Diagram

UML Graph:
<a href="https://ibb.co/h85mEb"><img src="https://preview.ibb.co/fTmF7w/system_uml.png" alt="system_uml" border="0"></a>

This online reading website works for everyone who wants to publish their own book online As an anonymous user, you can read and search the book resources on our website without login. 
There are 3 kind of end users, writer, reader, and editor. They have some common attributes and extend from the user class. A writer can post the book he wrote. Each book has its own attributes such as title, description, list of chapters and so on. A chapter can have its own contents. 
The reader can like the books. Book also can be liked by different readers. The editor can comment on the books. Book also can be commented by different editors. These many-to-many relations are reified to Like and Comment as shown in the diagram.  Reader and editor can follow many writers. This is shown as the Follow relationship in the diagram.