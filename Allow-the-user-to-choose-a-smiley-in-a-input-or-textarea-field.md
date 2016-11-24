## Allow the user to choose a smiley in a input or textarea field

SmileyBundle also allows you to search and add the symbol of a smiley directly from a textarea or simple input. Convenient to use a chat (for example) and thus allow users to access the list of available smileys and add them directly in their text !
You will only have to transform the smiley symbol before the display.
### Step 1 :
    #### Step 1.1 : Enable the route in your app/config/routing.yml file :
``` yaml
kay_smiley:
    resource: "@KaySmileyBundle/Resources/config/routing.yml"
    prefix:   /KaySmiley
```

    #### Step 1.2 : In your html page think of adding the following scripts :

``` html
<link href="{{ asset('bundles/kaysmiley/css/jquery.atwho.min.css') }}" rel="stylesheet" />
        
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.1/jquery.min.js"></script>
<script type="text/javascript" src="{{ asset('bundles/kaysmiley/js/jquery.caret.min.js') }}"></script>
<script type="text/javascript" src="{{ asset('bundles/kaysmiley/js/jquery.atwho.min.js') }}"></script>
```

    - Step 1.3 : Add to your textarea or input the class inputKaySmiley
``` html
<textarea class="inputKaySmiley"></textarea>
```

- Step 2 : Usage
    ```javascript
    $(document).ready(function(){
        var urlAjax = Routing.generate('kay_smiley_get_json_list_smiley');
        $('.inputKaySmiley')
            .atwho({
                at: ":",
                data: urlAjax,
                displayTpl: '<li><img src="${urlSmiley}" alt="Smiley"/></li>',
                insertTpl: "${symbole}",
                limit: 50
            })
        ;
    });
    ```
SmileyBundle uses At.js, if you do not want to use the SmileyBundle implementation or have more information about At.js : [At.js GitHub](https://github.com/ichord/At.js)