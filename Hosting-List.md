# Hosting-List

Course so far can be hosted on:

* __GitHub:__
  
  * Simply copy the url of the RAW document of your desired course, this is the original
    way. This way you can also refer to any branch or any version of a document.
    
    https://raw.githubusercontent.com/liaBooks/Lua-Programming/master/README.md#19
    
  * LiaScript now also support URL on the project level, if there is no more information,
    LiaScript assumes the master branch is the desired one with the standard README.md as
    default. 

    https://github.com/liaBooks/Lua-Programming/

  * Otherwise, simply go to your to your desired Markdown document and use this URL...

    https://github.com/liaBooks/Lua-Programming/blob/master/README.md

* __Dropbox:__

  Share a folder/file and copy share-link, the `www` will simply be replaced by `dl` and
  loaded to in LiaScript, but you can also change `www` to `dl` by your own..

  https://www.dropbox.com/s/vckqktrfyab1ahz/README.md

What are the other hosting services, and problems...

* GitLab: CORS problems, but maybe their API can be used to access projects
* Google Drive: CORS, did not find a suitable solution to get a valid download-link
* OneDrive: not tested yet
* what else is there on Android, IOS, Amazon? ...