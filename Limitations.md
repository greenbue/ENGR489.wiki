## Limitations

* Color blind users
* Mobile Application
* Some features are currently not available on mobile
* Should focus on getting it desktop ready
* Row chart's are not legendable - https://github.com/dc-js/dc.js/issues/836

### JQuery Click Simulation
With the current Jquery library, simulating user clicks are very limiting.
I had to research and read through the Jquery documentation. Current implementation would click the DOM objects but the associated events would not trigger. I am assuming that this is due to the event not propagating correctly.
However, there was a solution that was being worked on by the Jquery team that is somehow not well known yet.
https://github.com/jquery/jquery-simulate/blob/master/jquery.simulate.js

This separate simulate library makes it easier to reproduce the click events that will trigger all associated events.