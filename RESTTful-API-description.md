# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: RevMusic API is the missing piece in the puzzle of the currently available music related APIs, which mainly focus on offering, among other things, the search for music metadata, charts or lyrics, the creation of playlists, or the recognition of songs. RevMusic adds a new dimension to this supply of functionalities by providing an access to a myriad of human written reviews and ratings for a great variety of albums from multiple different artists and genres. Anyone can use the API to query these reviews, but only registered users can submit them.

The API makes it possible to search for album reviews based on genre, artist or album name. The number of returned reviews can be controlled by querying only for a given number of the most recent reviews, or determining a time frame during which the returned reviews must have been submitted. API also provides a way to get a summary of the reviews for a given album. The summary comprises the average of the ratings, the total number of the written reviews, and the total number of reviews submitted during the past three months, i.e., a measure of the review activity. Reviews can also be queried based on a username, which makes it possible to follow the album reviews written by certain, perhaps more renowned users. 

Registered users get an access to a wider variety of API functionalities. Besides submitting reviews, they can also modify and delete their own reviews through the API. In addition, they can tag album reviews as useful or not useful, and remove their tags. Users can also add information about new albums for reviewing and rectify already existing album information. This ensures that the API can provide a wide selection of album reviews from multiple different music genres.

The functionalities provided by the API are perfect for any music store, streaming or music listing applications, as the API makes it easy to attach real reviews alongside the albums, and consequently, eliminates the need of the applications to have their own systems for collecting user reviews.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: A user has basic information, including username, email and password. User has a right to use the API to submit reviews on albums, modify and delete the reviews it has written, create a tag on any review to mark it as useful, delete any tag it has assigned, create a new album for reviewing, and modify existing information on albums to correct inaccurate parts. Same user cannot review the same album twice. A user can also list all the reviews it has written, as well as list all the reviews it has tagged.

A tag can be added by a user to a review in order to mark it as "useful" or "not useful". A tag always targets some review. The idea is similar to like/dislike system; the tags of usefulness are supposed to indicate the quality of a review, which adds to the information the API can provide to its clients. The same user cannot tag the same review as useful several times, but otherwise a user can add a tag of usefulness to as many reviews as the user wants. A user can also remove any tag it has added.

A review has a written part, star rating between 1 and 5 (for the album), submission date, info of the user who wrote it, and the number of how many users have found it useful. Review always has a target album for which it has been written.

An album has an artist/artists, name, publication date, genre, duration, and the number of how many reviews it has been given. 

Diagram about the main concepts and relations among them:

![Concept Diagram](https://raw.githubusercontent.com/hennas/RevMusic/master/uploads/concepts.jpg)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: The RevMusic API could be used by clients to easily add a review system to, e.g., an online music store or a fan site. To display reviews on any site, the client only needs to request the relevant reviews and handle the visualization of data returned by the API. This allows sites to make their review system look distinctly different from others, even in cases where the same API is used. Additionally, by using the RevMusic API, adding new reviews to the site for users is as simple as selecting the wanted album, typing the review, selecting a rating, and pressing send. The site can then pass the reviews contents to the API. In the first case, the client would send a GET reviews request to the API with album names as parameter. In the second case, POST review would be called with the parameters being the user's name, review text, and the star rating.

Another use case for the API is harvesting consumer opinions on music. Record labels, producers, and artists can programmatically request the API for reviews related to their music, and perform any sort of analysis they want, e.g. natural language processing, in order to determine what their fans and critics think. The client uses the API by sending a GET reviews request with parameters set to correspond to their albums.

The third example application using the RevMusic API, is an application which allows users to define genres they are interested in. The application then shows a live feed of new reviews submitted to albums from that genre, allowing users to discover new artists. Alternatively, it can also be used to see (stalk) what others think about the users favorite music. The client uses the API by periodically sending a GET reviews request with the wanted genre as parameter.

Or finally, a spam bot which uses the API to create new positive or negative reviews or add tags to existing ones in an attempt to sway the public opinion. With a large number of bots this could actually have an effect. The client uses the API by sending POST reviews requests to certain albums. Additionally, the client requests other users reviews for the same clients and POSTs a "Mark as useful" tag to them.

## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: The [Trustpilot Product Review API](https://developers.trustpilot.com/product-reviews-api) is an example of a similar API. It allows its users to get product reviews, comments and conversations, as well as to create comments and conversations in response to reviews. Reviews can be requested from the API based on, e.g. stock-keeping unit (sku), locale, product URL, and number of stars. Most of the API calls require that a business unit ID is provided in the API call's URL, since it links reviews to, and identifies the company/user using the API. Comment related API calls require the comment ID in the URL. Responses returned by the API use the JSON format.

CRUD is used to perform very basic operations for data repositories, but the Trustpilot Review API, on the other hand, operates on URI identified resource representations which can be quite complex. Some of the API call responses also include hypermedia. An example of this is "Get product review summary", also shown in the table below. Its response contains the following:
```json
"links": [
    {
      "href": "<Url for the resource>",
      "method": "<Http method for the resource>",
      "rel": "<Description of the relation>"
    }
  ]
```
Thus, we classify the Trustpilot API as REST which utilizes hypermedia in some parts.

While we can't say for certain who uses the TrustPilot API, we can guess that it is used by companies that have reviews on TrustPilot. For example, [Gigantti](https://fi.trustpilot.com/review/www.gigantti.fi) has reviews there.

An example client using the API would be, e.g., a store. The client uses the API to obtain reviews for their products to see what people think of them. The store can then engage with their customers by commenting on the reviews through the API.

### Small overview of Trustpilot Review API calls
|**Method**|**Short URI**|**Parameters**|**Description**|
|:--------:|:-----------:|:------------:|:-------------:|
|GET|/product-reviews/business-units/<br/>{businessUnitId}/reviews|Business ID<br/>sku(Optional)<br/>Locale(Optional)<br/>Product URL(Optional)<br/>Starts (Optional)<br/>...|Returns reviews according to the given specifications.<br/>While sku and Product URL are listed as optional, one of them must be provided|
|GET|/conversations/{conversationId}/<br/>comments/{commentId}|Conversation ID<br/>Comment ID|Returns a single comment based on the given IDs|
|POST|/conversations/{conversationId}/comments|Conversation ID|Creates a new comment for the specified conversation.<br/>The comment's contents is provided in JSON format|
|GET|product-reviews/business-units/{businessUnitId}|Business ID|Returns a summary of reviews. Contains hypermedia content|

Another example of a similar API is the [Goodreads](https://www.goodreads.com/api/index) API. It also allows its users, among other things, to fetch reviews and comment on reviews. Additionally, it adds a social dimention to clients' applications by providing users with reviews, comments, and book details posted by their friends. Book reviews can be queried based on the books Goodreads ID, ISBN, and title. All three query methods have a different API call. By using the API users can also, e.g., follow authors, add books to their virtual bookshelves, and modify a list of books they own.

The Goodreads API responds with the JSON format and uses the basic uniform interface. Thus, we classify it as pure REST.

A real-world example of a site using the Goodreads API is the Staff Reviews section of [Marathon County's Public Library.](https://www.mcpl.us/catalogs/books/staff-reviews/adults)

A simple example of a client using the Goodreads API is an online bookstore. Reviews can be added to books being sold by querying the API with the book's ISBN. The response can then be used to visualize the reviews on the book's page. In addition, when a user visits a book's page, the user's friend list can be obtained through the API, and using the response's data, the user can be shown a list of his/her friends who also own the same book. 

### Small overview of Goodreads API calls
|**Method**|**Short URI**|**Parameters**|**Description**|
|:--------:|:-----------:|:------------:|:-------------:|
|GET|/book/show.FORMAT|Format<br/>Developer key<br/>Book ID<br/>Text Only<br/>Rating|Returns ratings for the book specified by the Goodreads ID|
|POST|/friend/add_as_friend.xml|User ID|Add the specified Goodreads user as a friend|
|DELETE|/review/destroy/12345?format=xml|Review ID|Delete the specified book review|

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview + main concepts section|Henna Kokkonen|7h|  
|API uses + related work|Tommi Järvenpää|6h| 