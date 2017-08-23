### Section 1
 1)	(For readers who know CSS) Create a new user, then use your browser’s HTML inspector to determine the CSS id for the text “User was successfully created.” What happens when you refresh your browser?         

                A:The id is the same number of position user include, so in my case
                is the second user the id was two. When i refresh the page the id 
                is the same (don’t build a new user) and the message close.

***
2)	What happens if you try to create a user with a name but no email address? 

                A:The system allow to create the user, don’t have a validation.

***
3)	What happens if you try create a user with an invalid email address, like “@example.com”?  
 
                A:The system alow too.

***
4)	Destroy each of the users created in the previous exercises. Does Rails display a message by default when a user is destroyed?  
 
                A:Yes and before this a  dialog asking if the user have certain to 
                destroy. The message display after destroy is ”user was 
                successfully destroyed”.

***  

### Section 2
1)	By referring to Figure 2.11, write out the analogous steps for visiting the URL /users/1/edit.  
 
		A:The user visit the page then the router see where are the right 
                rout to give acces then the controller call the model to give the 
                informations about user, then the controller give the response to 
                the page to user see.  

***
2)	Find the line in the scaffolding code that retrieves the user from the database in the previous exercise.  
   
		A:@users = User.all

***
3)	What is the name of the view file for the user edit page?  

		A:edit.html.erb

***

### Section 3
1)	(For readers who know CSS) Create a new micropost, then use your browser’s HTML inspector to determine the CSS id for the text “Micropost was successfully created.” What happens when you refresh your browser?  

		A:The id is incremental, for this two user the first is 1 and the 
                second 2. When refresh the browser the mensage desapear.  

***
2)	Try to create a micropost with empty content and no user id.   
   
		A:The system allow to create.  

***
3)	Try to create a micropost with over 140 characters of content (say, the first paragraph from the Wikipedia article on Ruby).  

         A:The system allow to create this micropost.  
  
***
4)	Destroy the microposts from the previous exercises.  
  
	  A:I’ve destroyed all the content  

***

### Section 4
1)	Try to create a micropost with the same long content used in a previous exercise (Section 2.3.1.1). How has the behavior changed?  

	        A:A message error occurred: Content is too long (maximum is 140 characters)  
  
***
2)	(For readers who know CSS) Use your browser’s HTML inspector to determine the CSS id of the error message produced by the previous exercise.  

	A:The id is : error_explanation  
  
***

### Section 5
1)	Edit the user show page to display the content of the user’s first micropost. (Use your technical sophistication (Box 1.1) to guess the syntax based on the other content in the file.) Confirm by visiting /users/1 that it worked.  

	A:Worked fine: 
                        ` <p>`  
                            `<strong>Micropost:</strong>`  
                            `<%= @user.microposts.first.content %>`  
                         `</p>`  

***
2)	The code in Listing 2.16 shows how to add a validation for the presence of micropost content in order to ensure that microposts can’t be blank. Verify that you get the behavior shown in Figure 2.16.    
  
	A:Yes i get the same message.  
  
***
3)	Update Listing 2.17 by replacing FILL_IN with the appropriate code to validate the presence of name and email attributes in the User model (Figure 2.17).  
  
	A:The codes of FIL_IN is validates :name and validates :email  
  
***

### Section 6
1)	By examining the contents of the Application controller file, find the line that causes ApplicationController to inherit from ActionController::Base.  
  
	A:line one : class ApplicationController < ActionController::Base  

***
2)	Is there an analogous file containing a line where ApplicationRecord inherits from ActiveRecord::Base? Hint: It would probably be a file called something like application_record.rb in the app/models directory.  
  
	A:I find it:  
        class ApplicationRecord < ActiveRecord::Base  
          self.abstract_class = true  
        end  
***

### Section 7
1)      Create a few users on the production app.   

        A:Users created  

***
2)      Create a few production microposts for the first user.  
  
        A:Microposts created  

***
3)      By trying to create a micropost with content over 140 characters, confirm that the validation from Listing 2.13 works on the production app.   
 
        A:The micropost was posted in the system.



