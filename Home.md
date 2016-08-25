# Welcome to the notify wiki!

Notify sends messages on article creation or existing article editing in front end (site) and back end (admin).
Messages are sent to:
- category owner(s) (aka the "created by" user(s))
- the user group(s) selected in the plugin parameters

Messaging uses core messages functionality. User(s) receive an email a message has been sent.
The email just contains the link to the message component list (com_messages) in the back end.
User can open the message and see the URL to the added or changed article. The URL is an administrator link.

## "Don't shoot the messenger!"

This plugin just sends out the message. Use core ACL to create your workflow. ie:
- create/modify a group that is allowed to only create and edit own but not publish (and preferrably not delete of course ;) )
- allow the owner(s) of categories to edit state
- when a user in the authors group creates an article, a message is sent to category owner
- category gets notified and can open the article for edition and changes
- category owner can also reply through com_messenger
- ...
- category owner can change state and publish

## Extra
 
The messaging part in the code I copied from joomla plugin (/plugins/content/joomla/joomla.php) made some changes to it.

When you use a plugin that suffixes your admin url with a query string for security reasons, that is not picked up by notify plugin.

As always anything in the world can do with some improvement. Feel free to improve.
