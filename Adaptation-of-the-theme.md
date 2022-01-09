## The footer
The file [_includes/footer.html](../blob/main/_includes/footer.html) was changed to show the DXFG logo and the CC ShareAlike license. 

A small change was made to to the `footer` in [css/customstyles.css](../blob/main/css/customstyles.css) (to remove vertical space after the horizontal rule).

## Navigation along the top
### The Nav sidebar button
A button is available on the top navigation bar to control the appearance of a navigation panel on the side. I created a `nav_button` frontmatter element to control this and inserted the following in [_includes/topnav.html](../blob/main/_includes/topnav.html)

```HTML
<!-- toggle sidebar button -->
{% if page.nav_button == true %}
  <li><a id="tg-sb-link" href="#"><i id="tg-sb-icon" class="fa fa-toggle-off"></i> Nav</a></li>
{% endif %}
```
The Nav button does not appear unless `nav_button: true` appears in the page's front matter.   

### Other topbar navigation items
The search box is also defined in [_includes/topnav.html](../blob/main/_includes/topnav.html).

Other items in the top navigation bar are defined in [_data/topnav.yml](../blob/main/_data/topnav.yml).

## The config file
The config file [_config.yml](../blob/main/_config.yml) must be set up initially according to the instructions given in the documentation theme.

In addition, the defaults for a `page` layout were changed so that the in-page contents and side-bar navigation does not appear by default.