# Glossary

 **Annotation:** A  metadatum attached to a data in order to explain what the data is about.

 **Article:** Documents which are shared by users explaining their opinion about a particular subject.

 **Basic user:** A user in system who can follow other users, chase certain events, read and comment on articles and trace their favorite commodities.

 **Comment:** User's idea about a certain article or a trading equipment.

 **Downvoting:** An action taken in order to show that a certain article is disliked by the user.

 **Economic Event:** An event which has an impact on economy.

 **Follow:**  An action taken by the user in order to see all of another user's posts in their own content feed.
 
 **Guest:** A user that is unregistered to the system.

 **Moving Averages:** Mean of time series data (observations equally spaced in time) from several consecutive periods.
 
 **Password:** A string of characters that allows access to an user account.

 **Prediction Success Rate (PRS):** A rate on user's profile page that shows what percent of user's predictions were successful.
 
 **Previous Close:** Price of a stock or market index was when the market closed.

 **Semantic Search:** A searching technique in a which a search query aims to not only find keywords, but to determine the intent and contextual meaning of the the words a person is using for a search.

 **Trading Equipment:** Trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.

 **Trading User:** A user who has all the privileges of a basic user and also investment privileges.

 **Upvoting:** An action taken in order to show that a certain article is liked by the user.


***
 
# Requirements
## A. Functional Requirements
   * ### 1. User Requirements
       * #### 1.1. Registered User Requirements
          * #### 1.1.1. Signing Up
            * **1.1.1.1.** Users shall be able to choose between basic user and trading user while signing up.
            * **1.1.1.2.** Basic users shall be able to sign up by providing their e-mail address, password, name, surname and location.
            * **1.1.1.3.** Trading users shall be able to sign up by providing their identity number and IBAN, additionally.
            * **1.1.1.4.** Users shall be able to sign up via their Google accounts.

            * **1.1.1.5.** E-mail addresses shall be unique.
            
            * **1.1.1.6.** E-mail addresses and passwords shall be used for authentication.

              * **1.1.1.6.1.** A link shall be sent to the users' e-mail address for verification.

              * **1.1.1.6.2.** Users shall be able to sign in to their accounts upon clicking the provided link.

            * **1.1.1.7.** Users shall be able to specify their location through Google Maps.
          * #### 1.1.2. Signing In
             * **1.1.2.1.** Users shall be able to sign in to their accounts by entering their e-mail address and password.

             * **1.1.2.2.** Users shall be able to sign in via their Google accounts.
           * #### 1.1.3. User Interactions
             * **1.1.3.1.** Users shall be able to follow other users and trading equipment of their liking.

             * **1.1.3.2.** Users shall be able to read and share articles regarding a subject they choose.

             * **1.1.3.3.** Users shall be able to comment on trading equipment and other users' articles.

             * **1.1.3.4.** Users shall be able to rate other user's articles and comments in terms of upvoting and downvoting.

             * **1.1.3.5.** Users shall be able to set alerts for different levels of trading equipment and economic events.

           * #### 1.1.4. User Profiles
    
               * **1.1.4.1.** Users shall have at least one portfolio in their profile.

                 * **1.1.4.1.1.** Users shall be able to rename their portfolio.

                 * **1.1.4.1.2.** Users shall be able to add any trading equipment to their portfolio.

                 * **1.1.4.1.3.** Users shall be able to share their portfolio.

               * **1.1.4.2.** Users shall have a profit/loss section in their profile.

                 * **1.1.4.2.1.** Profit/loss section will be private to the user.

                 * **1.1.4.2.2.** Users should be able to see their profit/loss amount in terms of the currency they choose.
                 * **1.1.4.2.3.** Users shall be able to manually enter investments to see calculated profit/loss.

               * **1.1.4.3.** Users shall have an event section in their profile.

                 * **1.1.4.3.1.** Users shall be able to chase economic events with different significance levels.

                 * **1.1.4.3.2.** Users shall be able to filter economic events according to their country and significance level. 

               * **1.1.4.4.** Trading users shall have an investment section in their profile.

                 * **1.1.4.4.1.** Trading users shall be able to invest on any trading equipment, make a buy order for a specified rate and set stop/loss limits.
              
               * **1.1.4.5.** Basic users shall be able to upgrade to a trading user.  

               * **1.1.4.6.** Users shall have profiles which are either public or private to the other users.

                 * **1.1.4.6.1.** Users shall have to follow the user who has a private profile in order to see the contents of the profile.

                 * **1.1.4.6.2.** Users shall be able to see all the contents of a public profile.

               * **1.1.4.7.** Users shall have their prediction success rate in their profile and it will be visible to all of the users regardless of their privacy status.

               * **1.1.4.8.** Users shall have an article section where they can create and share articles.

               * **1.1.4.9.** Users shall have followings and followers sections in their profile.

               * **1.1.4.10.** Users shall have a notification section in their profile.

                 * **1.1.4.10.1.** Created alerts for events shall be displayed in notification section.

                 * **1.1.4.10.2.** When another user rates or comments on an article the user wrote, the user shall be notified and shall be able to see the notification in the notification section. 
       * #### 1.2. Unregistered User Requirements

         * **1.2.1.** Guest users shall not be able to have a profile page.
 
         * **1.2.2.** Guest users shall be able to only read the articles and comments, however, they shall not be 
able to add any comment or write any article.

         * **1.2.3.** Guest users shall not be able to follow other users or any trading equipment.
         * **1.2.4.** Guest users shall be able to view events.

   * ### 2. System Requirements
      * #### 2.1. Searching Requirements
         * **2.1.1.** System shall provide searching functionality for users to search for other users, trading equipment, economic events and articles.

         * **2.1.2.** Searching functionality shall consider all the information available in user profiles and trading equipment.

         * **2.1.3.** System shall allow semantic search which will try to show semantically similar search results based on the context information provided in the semantic tags.

         * **2.1.4.** System shall support location-based search.
      * #### 2.2. Recommendation Requirements
         * **2.2.1.** System shall include a recommendation system.
         * **2.2.2.** System shall recommend articles or trading equipment to the users based on their histories.
      * #### 2.3. Notification Requirements
         * **2.3.1.** The system will notify users in accordance with their alerts.

         * **2.3.2.** The system will notify users when they are followed by other users.
      * #### 2.4. Trading Equipment Requirements
         * **2.4.1.** System shall provide trading equipment with following functionalities:
           
           * **2.4.1.1.** Previous close.

           * **2.4.1.2.** Percentage change with previous close. 

           * **2.4.1.3.** Amount change with previous close.

           * **2.4.1.4.** Day’s range.

           * **2.4.1.5.** Moving averages.
      * #### 2.5. Event Requirements
         * **2.5.1.** System shall provide events which have different significance levels.

         * **2.5.2.** System shall support event searching and filtering based on significance level and country.


## B. Non-functional Requirements
   * ### 1. Availability & Accessibility
     * **1.1.** System shall be accessed by a native web application and a native Android application.
     
     * **1.2.** Application shall be able to be deployed on a remote and manually configurable server.

     * **1.3.** System shall be available %99 of the time.
     
     * **1.4.** System shall be available in English.

     * **1.5.** System shall support Turkish characters.
   
   * ### 2. Performance
     * **2.1.** Response time for a request should be less than 2 seconds. 

     * **2.2.** System shall support search requests and handle them in less than 2 seconds.
   * ### 3. Annotation
     * **3.1.** System shall support W3C Web Annotation Data Model and W3C
Web Annotation Protocol so that the contents can be annotated by users.
   * ### 4. Security
     * **4.1.** System shall prevent any unauthorized access to data by encoding it.
      
     * **4.2.** Passwords shall contain minimum of 8 characters, having at least one upper case letter, one lower case letter and one number.

     * **4.3.** System shall store passwords in database using encryption.

     * **4.4.** System shall check user queries against SQL injection attacks.
   * ### 5. Privacy
     * **5.1.** System shall ask for permission of users on sharing their own private data via a privacy policy agreement.
