# Functional Validation

## Overview

## Web Form Validation

Let's take a common example of validation that occurs within a web application. As an example, we'll say that a form is collecting information about a person who is going to be added to a database of people. The following fields are being collected:

* First Name
* Last Name
* Age
* Email
* Telephone

After the information is POST'ed into the service, one of the first jobs will be to validate that the information is correct. So let's say that the following information was given to us: 

* "124"
* "Johnson"
* 3z
* this@that
* 12-23-34

There is a lot of bad data here, and we need to figure out what data is bad and send back a message on what needs to be corrected. We first identify that the first name needs to be alpha characters only, so we send back this message to our user. They correct the data, and resubmit. Then they get another message back saying that their age is incorrect and can only be numeric characters. They correct this and resubmit, getting back another message that their email address is incorrect, and so on and so on. Now you can see that this would be incredibly frustrating to get these errors one at a time. Why not just send all the known issues at once? 

Of course this is what we would do, limiting the number of submissions the user needs to make to give us valid data. The question becomes, how do you accumulate validation errors in a function way?

## 

