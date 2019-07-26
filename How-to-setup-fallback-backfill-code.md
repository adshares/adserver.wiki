Adshares adunits can be integrated to serve only a portion of the traffic. You can fallback to other ad networks if Adshares  cannot serve ads at the time.

Adshares could not be able to serve ads either because adserver is unavailable or because adzone options prevents it from finding ads. For example adunit can be used only to serve adblock traffic with `adblock_only` option. In this situation backfill code will be rendered for every user that is NOT using adblock.

[List of available adzone options](https://github.com/adshares/adserver/wiki/List-of-available-Adzone-options)

## Example
Fallback code should be put inside zone div enclosed in html comment
```html
<script src="http://example.com/-/find.js" async></script>

<!-- Serve only for adblock users -->
<div class="xaabbccddeeff" data-options="adblock_only" data-zone="018ac5d9e1eb426abb20bbd52ce7911d" style="width:728px;height:90px;display: block;margin: 0 auto">   
    <!--backfill
    <script async src="https://other.adnetwork.example.com/ads.js"></script>
    <div class="otherAdnetwork" data-zone="C-217445a0038c1c1d2e"></div>
    -->
</div>
````
If using html comments is not possible backfill can be put instide `<style>` tag with type `app/backfill`
```html
<script src="http://example.com/-/find.js" async></script>

<!-- Serve only for adblock users -->
<div class="xaabbccddeeff" data-options="adblock_only" data-zone="018ac5d9e1eb426abb20bbd52ce7911d" style="width:728px;height:90px;display: block;margin: 0 auto">
    <!--  style tag is only a container --> 
    <style type="app/backfill">      
        <!-- Render this code in other conditions -->
        <script async src="https://other.adnetwork.example.com/ads.js"></script>
        <div class="otherAdnetwork" data-zone="C-217445a0038c1c1d2e"></div>
        <!-- End of fallback/backfill code -->
    </style>
</div>
````