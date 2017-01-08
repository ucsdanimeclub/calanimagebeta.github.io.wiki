
# Updating the GBM Info
Open up `index.html`. You should see a section that looks like this (note the id = "showing"):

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

## Short Version
- Update the link in the `<a href>` tag with the link for the Facebook event page of the GBM.
- Update the text containing the GBM name
- Update the GBM description
- Update the location, date, and time as shown above   
(note: the font used does not have parentheses, so I've been using \< and \> as substitutes. HTML will not accept simply \< or \>, however, you have to use `&lt;` for less than and `&gt;` for greater than.)
- Update the GBM picture and save as in the `images` folder as `upcoming_showing.jpg`. Picture should ideally be a square image (any size is fine).

## Long Version (completed version coming soon!)
Let's break down this code:
- `<h2 class="featurette-heading"><id="showing">Upcoming Showing</h2>`: '
 
    `<h2>` is a header tag. In html, there are headers from `<h1>` to `<h6>`, each of which are a different size. `<id>` is a way to separate/differentiate and organize different sections of your html code. Overall, you don't need to change this part.

- `<p class="lead"><a href="https://www.facebook.com/events/201717816922491/">Fall Quarter GBM 6: Happy Halloween!</a></p>`

    `<a href>` is the way to link a URL in HTML. Make sure to put the URL within quotes! You can see here that we are linking to the Facebook event page for the GBM. Make sure you also change the base text (in this case, "Fall Quarter GBM 6: Happy Halloween!") to the info/name of the GBM that we are on.

- 