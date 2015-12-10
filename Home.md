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