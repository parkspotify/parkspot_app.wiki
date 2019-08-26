## Why are we using Here?

Here provides fresh, high-quality, professionally-designed maps in over 196 countries, in multiple languages. They are available in a variety of map styles and rendering technologies.
When choosing a map engine we thought about Google Maps at first, because some of us have worked with their API already. But digging deeper into Google Map's current pricing reveiled some changes that make using Google Maps more expensive.
Having a large online community in mind we started looking for alternatives.
First we took a look at open source software like OpenMaps. After trying it out, we saw that the API is far from convenient and looking for problem solutions tricky. That's why we started looking for different APIs and stumbled upon Here Maps, which have a good API and support. The pricing is much better than Google Maps and will be sufficient for the first project steps to develop, test and use.

## How to use Here
Good tutorials can be found here: https://developer.here.com/documentation
First of all you need to register and get your API key which has to be inserted into the manifest file. When done this proceed with next steps.
Basically a fragment has to be inserted into the layout:

`<fragment 
            class="com.here.android.mpa.mapping.SupportMapFragment"  
            android:id="@+id/heremap"  
            android:layout_width="match_parent"  
            android:layout_height="match_parent"/>`

To activate the fragment you have to add some logic in the fragment or activity:

`HereMapFragment fragment = new HereMapFragment();
 mapFragment.init(new OnEngineInitListener() {
                @Override
                public void onEngineInitializationCompleted(OnEngineInitListener.Error error) {
                    if (error == OnEngineInitListener.Error.NONE) {
                        // retrieve a reference of the map from the map fragment
                        map = mapFragment.getMap();
                        // Set the map to a geopoint
                        map.setCenter(new GeoCoordinate(48.78232, 9.17702, 0.0), Map.Animation.NONE);
                        // Set the zoom level to the average between min and max
                        map.setZoomLevel(map.getMaxZoomLevel() + map.getMinZoomLevel());
                    } else {
                        System.out.println("ERROR: Cannot initialize Map Fragment");
                    }
                }
            });`