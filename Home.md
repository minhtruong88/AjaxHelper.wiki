Welcome to the AjaxHelper wiki!

This AjaxHelper library is a library to decouple the code from the front end page with four methods
FindByID,FindByClass,SetValueByID, and SetValueByClass.

example:

    <!DOCTYPE html>
    <html lang="en-US">
    <head>
	<link href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet"          integrity="sha256-7s5uDGW3AHqw6xtJmNNtr+OBRJUlgkNJEo78P4b0yRw= sha512-nNo+yCHEyn0smMxSswnf/OnX6/KwJuZTlNZBjauKhTK0c+zT+q5JOCx0UFhXQ6rJR9jg6Es8gPuD2uZcYDLqSw==" crossorigin="anonymous">
	<script src="http://ajax.googleapis.com/ajax/libs/jquery/2.2.0/jquery.min.js"></script>
	<script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js" integrity="sha256-KXn5puMvxCw+dAYznun+drMdG1IFl3agK0p/pqT9KAo= sha512-2e8qq0ETcfWRI4HJBzQiA3UoyFk6tbNyG+qSaIBZLyW9Xf3sWZHN/lxe9fTh1U45DpPf07yj94KsUHHWe4Yk1A==" crossorigin="anonymous"></script>
	<script src="AjaxHelperLibrary.js"></script>
	<script>
		var ajaxObject = new AjaxHelper.AjaxClass($);
		
		//ajaxObject.IncludeJqueryAndCss();
		
		$( document ).ready(function() {
			ajaxObject.FindByID("test").click(updateText);
			ajaxObject.FindByID("mybutton").click(buttonClick);
		});
		

                //all this js code below can be moved to another js library and make the front page simple
		function buttonClick()
		{			
			ajaxObject.SetText( ajaxObject.FindByID("mybutton"), "clicked me");
			ajaxObject.SetText( ajaxObject.FindByID("test"), "hello world!");
		}
		
		function updateText()
		{
			ajaxObject.Set(ajaxObject.FindByClass("me"), "this is not a label", AjaxHelper.SetType.Text);
		}
	</script>
    </head>
    <body>
	<label id="test" class="me" >this is a label</label>
	<br/>
	<button id="mybutton" class="me btn btn-primary">click</button>
    </body>
    </html>
