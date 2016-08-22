To complete this project, open this project's directory in a text editor. A text editor like [Atom](https://atom.io/) or [Sublime Text](https://www.sublimetext.com/) will do that job.

The file called `/src/assets/main.js` is where all of your JavaScript code will be written. Open this file in your text editor and file to complete these steps:

## Step 1: Make an Ajax Call

Start by [finding your Report Card URL](https://github.com/codeschool/project-jquery-badges/wiki/How-to-get-your-Report-Card-URL) on CodeSchool.com and an Ajax request that follows the following requirements:

- Make an AJAX request to your Report Card URL
- Set the `dataType` as `jsonp`
- Be sure to add a `success` callback defined

You can see a [sample Ajax request](https://github.com/codeschool/project-jquery-badges/wiki/Sample-Report-Card-Ajax-Request) that is compatible with this step here.

## Step 2: Add DOM Elements

Within the `response` we received from our API call there will be an array of the courses you've completed on Code School. You can access this array within the `response.courses.completed` field.

Let's iterate through this array and add elements into a `<div>` that has `badges` as its ID.