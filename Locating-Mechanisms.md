## Locator yaml files.

Locator yaml files store the location of the web page elements to be used within your tests. Locator yaml files are stored within your /conf folder.

The following object identifiers or locators are supported _id, name, css, path_, and should be used in that order of precedence whenever possible

## Examples:
### id: 
>     with html:
>     <h1 id="myHeader">Hello World!</h1>  
>
>     locator file entry:
>
>     id: 
>       home-page.my-header: 'myHeader'



### name:
>     with html:
>     <a name="header">Hello World!</a> 
>
>     locator file entry:
>
>     name: 
>       home-page.my-header: 'header'

### css:
>     with html:
>     <div class="header"></div>
>
>     locator file entry: 
>
>     css:
>       home-page.my-header: '.header'

### xpath:
>     with html:
>     <body>
>       <div class="header"></div>
>     </body>
>
>     locator file entry: 
>
>     xpath:
>       home-page.my-header: '/html/body/div[1]'


findByKey annotation