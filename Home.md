#                                     Outfit: Figure out what to wear 

Deciding what to wear can be difficult, and we’ve all asked a friend “How do I look?”. People, especially young people, now send selfies with different outfits to their friends, asking what they think. Our app, Outfit, enables people to do this with large numbers of other people so that it is easy to gather feedback and decide what to wear. 

##                       _Outfit is crowd-sourced A/B testing for personal fashion._ 

## Here’s a basic overview of how it works: 
You can’t decide between outfit A and outfit B. 
You take a selfie in each outfit and create a poll on the app.
Other users vote on which outfit they prefer. 
You view the results and see, for example, that A was far more popular than B, so you go with A. 
The users that picked A, the winning outfit, receive “Style Points.”  

In addition to helping people develop their personal fashion, Outfit has a second value proposition: entertainment. It is fun to see other people voting on your stuff. This is why Facebook Likes are powerful. It is also fun to vote on polls. The “Style Points” feature introduces a game element into the app, which will incentivize users to spend time on the platform. This point system also allows for prizes and rewards which will further foster user engagement. 

Sponsored content has a natural place in the app. Brands can create polls of their own and ask users to vote on two items from a new line. To a user, advertisements in the app will not feel like advertisements at all. In fact, sponsored content would be some of the best on the app because companies can dedicate more resources to crafting high quality polls. Outfit would also serve as a valuable source of market research. Companies can use the results of their polls to gauge customer sentiment about particular products. 

A second monetization opportunity is made possible by our integration of Google Vision API. Say that a voter likes a white Oxford shirt that they see someone wearing in a poll. They can tap on the photo, and the Google Vision API analyzes it and determines the articles of clothing that are present in the photo. The app then searches for these items on online shopping platforms and shows the user where they can purchase similar items. Companies could pay for the rights to certain keywords like, “white Oxford shirt” or “white button-down.” Online marketplaces could pay to have queries directed to their site. Data from searches can reveal trends in consumer demand, which fashion companies could use to inform the products they design and ship. 

## Our technical stack 

Outfit is a stateful mobile app built using React Native and Redux. The intuitive user experience is driven by custom swipe navigation functionality and seamless integration with the mobile phone’s camera roll. We persist and retrieve user data through a server that is built with Express and MongoDB. We integrate Facebook OAuth in order to ensure that user accounts on our app are genuine. We also integrate Google Vision API to filter out lewd content and allow users to shop for items that they see in polls. 

