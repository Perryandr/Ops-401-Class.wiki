[Understanding SQL Injection, Identification, and Prevention](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)



1.  What is SQL injection?

Commands as SQL Injection attacks are built upon the notion of altering what you would expect to happen and slipping past your defenses. SQL queries are like commands that can change the database without someone knowing.

2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?

An attacker can exploit a SQL injection vulnerability by manipulating the input fields to inject malicious SQL code. As a result of successful SQL injection, the attacker bypasses the authentication mechanism and gains unauthorized access to the application. The application responds to the modified query by returning data for all users since the condition '1'='1' is true for every row.

3. What are some ways to prevent SQL injection attacks on a web server?

_**Database**_

*     Sufficient and appropriate database user permissions set
*     Extraneous or unused database features disabled
*     Database logging enabled
*     Database backup / restore procedure
*     Database connection filtering procedures enabled (example: MySQL has options to prevent execution of multiple SQL statements in a single query)
*     Database drivers up to date

_**Application**_

*     Using filtering options
*     Using parameterization options
*     Using DB calls only when needed? (Could you use a static site generator?)
*     Code lint/checks for potential SQL injection points
*     Manual check for SQL Injection prone points
*     Application logging

_**Web Server / Web Firewall**_

*     Use WAF SQL Injection pre-filters
*     Rate limit to prevent mass SQL Injection attempts
*     Alert on SQL Injection pattern attempts
