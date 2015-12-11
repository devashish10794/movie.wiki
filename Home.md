Movies Search Engine is a platform where users can search Actor's/Actress's top movies and their details. It crawls data from "imdb.com" and gets updated if the search is made after 24 hours from present data in the database.

It uses:
1. Apache: Apache is the actual web server application that processes and delivers web content to a computer. Apache is the most popular web server online, powering nearly 54% of all websites.

2. MySQL: Every web application, howsoever simple or complicated, requires a database for storing collected data. MySQL, which is open source, is the world’s most popular database management system. It powers everything from hobbyist websites to professional platforms like WordPress. You can learn how to master PHP with this free MySQL database for beginners course.

Movies Search Engine Database (movies.sql) consists of 2 Tables:- 
a) movie 
{ `sno`,`actor`,`actor_id`,`mov1`,`mov1_link`,`mov2`,`mov2_link`,`mov3,`mov3_link`,`time`}
PRIMARY KEY (`sno`),UNIQUE KEY `actor_id` (`actor_id`)
b) movie_list
{`sno`,`time`,`id`,`img`,`name`,`rate`,`rev1`,`rev2`,`rev3 }
PRIMARY KEY (`sno`),UNIQUE KEY `id` (`id`)

3. PHP: PHP stands for Hypertext Preprocessor. It is a server-side scripting language that powers some of the most popular websites in the world, including WordPress and Facebook. It is open source, relatively easy to learn, and works perfectly with MySQL, making it a popular choice for web developers.

Movies Search Engine uses DOMDocument for crawling data from imdb.com:- 
a) DOMDocument::loadHTML — Load HTML from a string
The function parses the HTML contained in the string source. Unlike loading XML, HTML does not have to be well-formed to load. This function may also be called statically to load and create a DOMDocument object. The static invocation may be used when no DOMDocument properties need to be set prior to loading.

4. Bootstrap is a free and open-source collection of tools for creating websites and web applications. It contains HTML- and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. It aims to ease the development of dynamic websites and web applications.

Workflow :- 
index.php -> search.php -> actor.php -> movie.php
1. index.php :- It consists of form which forwards the search to page "search.php" in "get" variable
2. search.php :- It catches "get" variable send from "index.php" and search all the top actors/actresses related to your search on imdb and fetches the result using "DOMDocument parser" and pass the result to "actor.php" in form of "get" variable and stored in database.
3. actor.php :- It catches "get" variable send from "search.php" and search the top 3 movies on imdb of previously searche dactor/actress and fetches the result using "DOMDocument parser" from imdb and pass the result to "movie.php" in form of "get" variable and stored in database.
4. movie.php :- It catches "get" variable send from "search.php" and search the top 3 movies details on imdb of previously searched top movies and fetches the result using "DOMDocument parser" from imdb and displays the result in "table format" and result is stored in database.