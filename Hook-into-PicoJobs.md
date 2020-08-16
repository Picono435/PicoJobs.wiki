This page is about how to hook your plugin with PicoJobs. If you didn't know PicoJobs has it own API that allow you to make a lot of things that may help you creating your server or plugin. So let's start!

Please note, that the examples in this page are always for the lastest versions of PicoJobs API.

## First Steps
Before you can actually make use of PicoJobs API, you first have to import it into your project.

### Import using Maven

`	<repositories>`
		`<repository>`
		    `<id>jitpack.io</id>`
		    `<url>https://jitpack.io</url>`
		`</repository>`
	`</repositories>`
	`<dependencies>`
	    `<dependency>`
	        `<groupId>com.gmail.picono435</groupId>`
	        `<artifactId>picojobs</artifactId>`
	        `<version>1.0-alpha</version>`
	    `</dependency>`
	`</dependencies>`