# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<li>A simple testing showing that your ORM works as expected</li>

<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
<li>Write tests</li>
</ol>
</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 9 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# Database design and implementation

## Database design
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>3.25</strong> points after completing this section.
<ul>
<li>Design of database is coherent: <strong>1.0</strong></li>
<li>Each model and its attributes are named: <strong>0.5</strong></li>
<li>Details for attributes are provided (datatype, default value, characteristics etc.): <strong>0.5</strong></li>
<li>Foreign keys follow the relationship diagram from deadline 1: <strong>0.75</strong>
	<ul></li>
		if necessary, you can update your diagram 
	</li></ul>
</li>
<li>Diagram with relations exist and present the foreign keys relations: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2:

**User:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer | positive numbers |  | unique = True<br/>nullable = False | primary key | 
| username | string | max 50 characters |  | unique = True<br/> nullable = False |  | 
| email | string | max 50 characters; must be valid email form |  | unique = True<br/>nullable = False |  |
| password | string | max 64 characters | SHA256 hash of the users password | nullable = False |  |

User model encases the registered users. We are only saving the absolute necessary from the users, i.e., their username, email and password. None of the fields can contain null values, and usernames and emails must be unique. Password is saved in the hashed form. (Note: email form validity is checked on the application side)

**Album:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer | positive numbers |  | unique = True<br/>nullable = False | primary key |
| unique_name | string | max 200 characters | Unique name for an album | unique = True<br/>nullable = False |  |
| title | string | max 150 characters | Album title | nullable = False |  |
| artist | string | max 50 characters | Album's performer | nullable = False |  |
| publication_date | date | any valid date | The date when an album was published | nullable = True |  |
| duration | time | valid times | Album duration in the format HH:MM:SS | nullable = True |  |
| genre | string | max 50 characters | Album's genre | nullable = True |  |

Album model encases all the albums that are available for reviewing. The only mandatory, not null information of an album are the album's unique_name, title and artist. In order to avoid doubles of the same album, an unique constraint requiring that the combination of title and artist fields must be unique is added to the model. (It is reasonable to assume that an artist would not publish two albums with the same name, or that two different artist with the same name would not both publish an album with the same name.)

Album info can be added only by registered users, but we are not saving any information of the user who has added the album info into this model.

We are assuming that each album can have only one primary artist, we are not addressing the situation where several artists have made an album in collaboration; we assume that such collaborations would have some sort of new artist name, i.e., a single artist name that covers all the artists involved.

Unique_name field is an unique identifier for an album (will be used in the resource URLs). The task of creating the unique_name falls to the user. Ideally, the album's lowercased title is used, but if it's taken, the second preferable option is the title_artist format. This means that, e.g., if the title of an album was Mayhem and the artist was Burzum, the unique_name would be mayhem_burzum. Note that this unique field does not remove the need for the unique constraint between title and artist fields. For example, if database already has an album where the unique_name is the album title lowercased, and somebody tries to add a new album where title and artist are exactly the same, but the unique_name is now in the from title_artist, the unique constraint will prevent this addition. (Of course this assumes that title and artist names are always given in the same correct, 'official' form, i.e., no typos, same capitalization)

**Review:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer | positive numbers |  | unique = True<br/>nullable = False | primary key |
| identifier| string | format: review_datetime | Unique identifier for review, datetime represents when the review was submitted/modified | unique = True<br/>nullable = False | |
| user_id | integer | positive numbers | User who wrote the review | nullable = False | Foreign key, references the user model |
| album_id  | integer | positive numbers | Album that the identifier targets | nullable = False | Foreign key, references the album model |
| title | string | max 150 characters | A title for the review (given by user) | nullable = False |  |
| content | text | any text string up to 50kB | Textual/written contents of the review | nullable = False ||
| star_rating | integer | positive numbers<br/>between 1-5 | Rating given by user (for the album) | nullable = False |  |
| submission_date | datetime | any valid datetime | The datetime when the review was submitted| nullable = False |  |

Review model encases all the written reviews. Nulls are not allowed for any attribute. User_id and album_id are foreign keys, and the deletion of their target rows will lead to the deletion of all associated reviews (cascade, same for updates even though in this case the foreign key addresses the primary key, which should not change). We add an unique constraint requiring that the combination of user_id and album_id attributes must be unique to prevent the same user from reviewing the same album twice.

The unique identifier field will be used in resource URLs; it is a combination of "review_" and the review's submission/modification datetime. For example, if the review was submitted at 2015-04-12 14:30:21, identifier would be review_20150412143021. We are assuming that there are no reviews submitted at exactly the same time.

**Tag:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer | positive numbers |  | unique = True<br/>nullable = False | primary key |
| identifier | string | format: tag_datetime | Unique identifier for tag, datetime represents when the tag was added | unique = True<br/>nullable = False | |
| user_id | integer | positive numbers | User who added the tag | nullable = False | Foreign key, references the user model |
| review_id | integer | positive numbers | Review which the tag was given to | nullable = False | Foreign key, references the review model |
| meaning | string | either string "useful" or "not useful" | what sentiment the tag indicates | default = "useful"<br/>nullable = False | |
| date_created | datetime | any valid datetime | The datetime when the tag was added | nullable = False |  |

Tag model encases all the tags a user has added to reviews. A tag can have two meanings: "useful" or "not useful". (Note: we are using string instead of numbers to make this expandable so that at some point, users could make their custom tags which naturally cannot be known beforehand) User_id references the user that has added the tag, and review_id references the review to which the tag was added. To make sure that no user can add several tags on the same review, we add an unique constraint requiring that the combination of user_id and review_id attributes must be unique.

The unique identifier field will be used in resource URLs; it is a combination of "tag_" and submission date (when the tag was added). For example, if a user added a tag at 2015-04-12 14:30:21, the identifier would be tag_20150412143021. We are assuming that there are no tags added at exactly the same time.

:pencil2:

Database diagram:<br/>
![Diagram](https://github.com/hennas/RevMusic/blob/master/uploads/db_Diagram.png)

## Database implementation
---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
		<li>Instruction on how to run the tests of your database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

<strong>NOTE</strong>: Your code MUST be clearly documented.  Check Exercise 1 for examples on how to document the code.

<strong> In addition, it should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Instructions to set up the database and run the tests are provided in the README.md file: <strong>0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>All properties of the table in the previous section are implemented correctly in the model (using correct types...): <strong>0.75</strong></li>
	<li>All Relations are correctly implemented (<i>0.25</i> if 1 or 2 minor errors, <i>0</i> otherwise): <strong>0.5</strong></li>
	<li>The naming of the attributes and relations are self-descriptive and additional functions for the models (if any) are correctly documented (input/output): <strong>0.75</strong></li>
	<li>All models from design tables are implemented. All implemented models appear in the design tables: <strong>0.75</strong></li>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

### Database testing
---
<details>
<summary>
:computer:&nbsp;&nbsp;<strong>Software that must be included in the section</strong>
</summary>

<bloquote>
<p>
In this course, showing that your code works is primarily your responsibility. Therefore we expect test cases that show that all of your methods work not just with correct parameters, but that they also handle error situations correctly. Tests should always cover the most common error scenarios that are easy to predict (e.g.foreign keys violations work correctly) 
</p>
<p>You should follow the testing methodologies shown in Exercise 1.</p>
<p>Some guidelines for the testing:</p>
<ul>
		<li>The code of the test MUST be commented indicating what are you testing in each case.</li>
		<li>For each model the test script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model from the database</li>
				<li>Test that onModify and onDelete work as expected</li>
                <li>Test possible errors conditions (e.g. foreign keys violation or other situation where Integrity error might be raised)</li>
			</ul>
		</li>
</ul>

<li>We recommend to include a set of scripts to setup your database and run your test.</li>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2.5</strong> points.
<ul>
<li>Methods in the test are correctly documented (functionality of each method): <strong>1</strong>(<i>0.25</i> if not all covered / <i>0</i> if just a few are covered)</li>
<li>Each model is tested with each one of the 4 CRUD operations (create, read, update and delete). Ondelete and onModify behaviour should also be tested: <strong>1.0</strong> (<i>0.75</i> if few operations missing. <i>0.5</i> if one model not tested. <i>0</i> if more than one model not tested). 
	<ul>
		<li>In order to get full points, all CRUD methods should be tested for each model. For each model the script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model instance from the database</li>
				<li>Additionally onModify and onDelete should be tested</li>
			</ul>
		</li>
	</ul>
</li>
<li>Test cases includes possible error situation (e.g. foreign key violation): <strong>0.5</strong></li>
<li>Tests run correctly: <strong>0.5</strong></li>
<li>The model implementation do not have errors. Note that course staff might do additional tests : <strong>0.5</strong></li>
</ul>

</bloquote>

</details>

:pencil2: *You do not need to write anything here. Just complete the implementation*

---
## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Database design + model implementation + tests | Henna Kokkonen | 7h | 
| Creating DB diagram + writing | Tommi Järvenpää | 1.5h | 
| Adding tests | Tommi Järvenpää | 8.5h | 
 