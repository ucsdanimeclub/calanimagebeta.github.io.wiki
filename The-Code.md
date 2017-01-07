# Working With The Code
Now that you've gotten the files, and gotten Git set up, we can now start working with the code!

## The Files and Folders

### Folders:
- `assets` folder: ignore, this contains Bootstrap code that we do not want to modify
- `dist` folder: ignore, this also contains Bootstrap code that we do not want to modify
- `fonts` folder: a folder containing all the font files that may be used in the website. This folder was created to keep everything organized, so if you want to use any other fonts, add them in here.
- `images` folder: a folder containing all the image files used in the website. Add any images you use in here.

### Files:
- `carousel.css`: The CSS file for the website. This file contains all the style information about the website (aka anything that makes the website look "pretty").
- `CNAME`: has to do with the website's URL. Ignore.
- `favicon.ico`: The little image next to the website's title on the browser tab when you open the website. Ignore.
- `history.html`: The history page on the website.
- `officers.html`: The officers page on the club website.
- `index.html`: **The main page of the website!** This is what you will be modifying when you need to edit GBM info or event info.

## Updating the GBM Info
Open up `index.html`. You should see a section that looks like this:

    <div class="container">
      <div class="row featurette">
        <div class="col-md-7" id="showing">
          <h2 class="featurette-heading"><id="showing">Upcoming Showing</h2>
          <hr id="showinghr">
          <p class="lead"><a href="https://www.facebook.com/events/201717816922491/">Fall Quarter GBM 6: Happy Halloween!</a></p>
          <p class="desc">Happy Halloween! As per tradition, we will be having our annual Halloween cosplay contest at GBM!.</p>
          <p class="lead" id="loc1"> Location: Meet up around Tapioca Express</p>          
          <p class="lead"> Date: October 31st &lt;Monday of Week 6&gt; </p>
          <p class="lead"> Time: 8PM </p>
        </div>
        <div class="col-md-5">
          <img class="featurette-image img-responsive img-circle center-block" src="./images/upcoming_showing.jpg" alt="Showing" id="upcomingshowingimg">
        </div>
      </div>
    </div>

### Short Version
- Update the link in the `<a href>` tag with the link for the Facebook event page of the GBM.
- Update the text containing the GBM name
- Update the GBM description
- Update the location, date, and time as shown above   
(note: the font used does not have parentheses, so I've been using \< and \> as substitutes. HTML will not accept simply \< or \>, however, you have to use &lt; for less than and &gt; for greater than.)

### Long Version
Let's break down this code:
- `<h2 class="featurette-heading"><id="showing">Upcoming Showing</h2>`: '
 
    `<h2>` is a header tag. In html, there are headers from `<h1>` to `<h6>`, each of which are a different size. `<id>` is a way to separate/differentiate and organize different sections of your html code. Overall, you don't need to change this part.

- `<p class="lead"><a href="https://www.facebook.com/events/201717816922491/">Fall Quarter GBM 6: Happy Halloween!</a></p>`

    `<a href>` is the way to link a URL in HTML. Make sure to put the URL within quotes! You can see here that we are linking to the Facebook event page for the GBM. Make sure you also change the base text (in this case, "Fall Quarter GBM 6: Happy Halloween!") to the info/name of the GBM that we are on.

- 