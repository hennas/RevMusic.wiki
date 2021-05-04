# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: **RESTful API:**

- Tags: we would like to add the tag functionality to our API, because it would be a good way to rate reviews based on how others have found them (were they useful or not). However, in the design we had that 'Tag problem' (explained in DL 3 wiki page). Course assistant gave us two solutions, but we did not use them, as the first was the same we already mentioned on the DL 3 page. The second was to create a top level resource for tags and then filter it, but that did not feel sensible either, because user requires a listing of tag items in order to edit and delete them, but reviews only need the summary (two different resource representations...)

- Authorization: Some functionalities of the API should be only available for the registered API users, so authorization is definitely needed. Unfortunately, we had no time to implement it during this project.

- Limitation that a user can only review the same album once: on retrospect we would most likely remove this limitation, because it would require for certain types of clients that their users should be given a way to create a user into our API, as is the case with our review site client. That is, if the client provides its users a possibility to post reviews to albums and stores the reviews to our API, each user needs their own account into our API.

- Limiting returned items from collections: Currently, only the review collection can be GET while limiting the number of returned items in some way (nlatest, timeframe). Similar functionality should be at least added to album, reviews by album and reviews by user collections, already preparing for the (hypothetical) situation, where the number of albums and reviews in the API would be enormous. (This should include 'revmusic:next' and 'revmusic:previous' hypermedia controls as well.)

- Searching from album collection based on artist, genre or album title: Currently we have implemented a search functionality only for review collection, i.e., results can be filtered using searchwords. Similar search functionality with query parameters for album collection would be very useful.

**Client application (music review site):**

- Adding users: we did not implement any way for the site's users to create a user into our API, which is needed for adding reviews to albums. Currently, two premade users can be used to add reviews to albums, 'admin' and 'ytc fan', but of course, there is that limitation of one review per user for the same album...

- Showing more results for albums and reviews: Currently, the section showing albums and reviews can only show 6 and 5 results respectively. We should implement a way to see more, e.g., by utilizing scroll box or next/previous functionality.

- More flexible search for albums: Currently searching albums from revmusic API requires exact match of album title, artist or genre. Should allow partial matches as well.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: Overall we are happy with the way we did things, but of course in the beginning, many concepts such as RESTful APIs, REST principles and hypermedia were new to us, and we had not designed and implemented an API before, so it was challenging to think about the API description (so that it indeed describes an API), what kind of database we should implement and what attributes we need and how those data models will map into different resources. So now that we know a lot more about these concepts and the whole process, it would be easier to start working with the project and we could do the designs even more carefully because we also have knowledge of how the design could be implemented.


## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: Our two main difficulties with the project were deciding the project topic and designing the API's resources, their connections, and the URI tree. When trying to come up with the project topic, we went through many ideas and none of them seemed good, e.g., due to us thinking that they wouldn't fulfill the minimum number of resources requirement. Creating the API design was also a very iterative process of thinking of a design and later scrapping it for a new one. Eventually we just had to stick with the current idea in order to not run out of time. Both of these difficulties can be attributed to our lack of experience designing APIs. Even now after completing the project, coming up with a new topic is difficult, but creating the design is surely easier than before. Additionally, writing the API documentation to Apiary was a very annoying process, especially since it was so time consuming.

The easiest part of the project was the actual programming of the API and the client. Both members of the team already had experience programming with Python and JavaScript. Also the example project provided by the course served as a good example on how to implement our design.

## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: **What to change:**
- In our opinion, ready course project ideas should be provided. This helps those that have a difficult time coming up with their own idea.
- The project's wiki template has some conflicting parts that should be updated, e.g., in _DL5. RESTful API client: Chapter Summary_, it is first stated that tests must be implemented, but later in the same text its said that implementing tests is not mandatory. Fixing those would make the tasks more understandable.

**What to keep the same:**
- The Lovelace exercises are good as is. No need to change them.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Future work + Lessons learnt|Henna Kokkonen|1.5h| 
|Comments about the course|Tommi Järvenpää|1h| 

