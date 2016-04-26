### Getting Curations Feed

Before you begin make sure you have visited [Curations Home](./Curations) to learn about Curations and for instructions on proper installation and configuration.

>**This page assumes you have a new application with a launch Activity Called MainActivity.**

Let's take a look at MainActivity's XML layout. You'll notice it has a CurationsRecyclerView with id "curations_demo_list". You can learn more about [Curations UI Containers](#curations-ui-containers) below.

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.bazaarvoice.curationsexample.MainActivity">

    <com.bazaarvoice.bvandroidsdk.CurationsRecyclerView
        android:id="@+id/curations_demo_list"
        android:layout_width="match_parent"
        android:layout_height="345dp"
        android:layout_gravity="center_horizontal|bottom"
        android:layout_alignParentTop="true"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true" />

</RelativeLayout>
```

The following code builds a request, sends it via a [CurationsRecyclerView](#curations-ui-containers), and receives a callback which is either successful and provides a List of `CurationsFeedItem` or is a failure and provides a Throwable with a descriptive message. 
```java
public class MainActivity extends AppCompatActivity implements CurationsFeedCallback {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        final CurationsRecyclerView recyclerView = (CurationsRecyclerView) findViewById(R.id.curations_demo_list);
        //Create list of desired groups to retrieve feed for.
        ArrayList<String> groups = new ArrayList<>();
        groups.add("__all__");

        //Builder used to construct CurationsRequest. Builder must be constructed with List of groups
        CurationsRequest request = new CurationsRequest.Builder(groups)
            //add other params. visit https://scissors.feedmagnet.com/docs/api/ for full list
            .limit(20)
            .hasPhoto(true)
            .build();

       //use CurationsRecyclerView instance to get Curations Feed and a CurationsFeedCallback to get handle successful and unsuccessful attempts to get Curations Feed
        recyclerView.getCurationsFeedItems(request, "MainGrid", this);
    }

    @Override
    public void onSuccess(List<CurationsFeedItem> list) {
        //successfully completed. Use feedItems to populate UI
    }

    @Override
    public void onFailure(Throwable throwable) {
        //failed to get feed. Descriptive throwable can be used to debug
    }
```

####Further Assistance
Refer to our [Example Application](./Example-Application) for a step-by-step tutorial on getting and displaying a Curations feed along with using Curations UI Containers for analytic events.

Refer to [Examples](./Examples) for a working app demonstrating getting and displaying a Curations feed along with using Curations UI Containers for analytic events.

#### Curations UI Containers

In order to provide Bazaarvoice with feedback about user interaction that can help produce easier Return On Investment reports, you should use one of the provided views to wrap either a single CurationsFeedItem view, or a group of CurationsFeedItem views. 

##### Wrap a single CurationsFeedItem view

Suppose you had the following layout to display a single `CurationsFeedItem` after fetching it as described above:
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="90dp">
        <ImageView
            android:id="@+id/image"
            android:layout_width="90dp"
            android:layout_height="90dp"/>
        <TextView
            android:id="@+id/text"
            android:layout_width="match_parent"
            android:layout_height="90dp" />
</LinearLayout>
```

In order to take this and provide Bazaarvoice with feedback you should wrap the `LinearLayout` with the provided CurationsView:

```xml
<com.bazaarvoice.bvandroidsdk.CurationsView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">
    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="90dp">
            <ImageView
                android:id="@+id/image"
                android:layout_width="90dp"
                android:layout_height="90dp"/>
            <TextView
                android:id="@+id/text"
                android:layout_width="match_parent"
                android:layout_height="90dp" />
    </LinearLayout>
</com.bazaarvoice.bvandroidsdk.CurationsView>
```

Finally, in the code, associate the inflated CurationsView object with the CurationsFeedItem it correlates to. An example of when you would do this is in the ```getView``` method of an Adapter

```java
class MyAdapter extends ArrayAdapter<CurationsFeedItem> {
    private List<CurationsFeedItem> feedItems;

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        ...
        CurationsFeedItem currentFeedItem = getItem(position);
        CurationsView curationsView = (curationsView) convertView.findViewById(R.id.curationsView);
        curationsView.setCurationsFeedItem(currentFeedItem);
        ...
    }
}
```

##### Wrap a group of CurationFeedItem views

Suppose you had the following layout to display a group of `BVProduct`s after fetching them as described above,

```xml
<android.support.v7.widget.RecyclerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsRecyclerView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

In order to take this and provide Bazaarvoice with feedback you should swap the `RecyclerView` with the provided `CurationsRecyclerView`,

```xml
<com.bazaarvoice.bvandroidsdk.CurationsRecyclerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsRecyclerView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

##### Extra options to wrap a group of CurationFeedItem views

If you wanted to use other ViewGroups in place of a `RecyclerView` the three other options in the SDK are...

CurationsListView
```xml
<com.bazaarvoice.bvandroidsdk.CurationsListView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsListView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

CurationsGridView
```xml
<com.bazaarvoice.bvandroidsdk.CurationsGridView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsGridView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

CurationsContainerView - If you wish to use a different ViewGroup than ListView, GridView, or RecyclerView (such as a LinearLayout) to display CurationsView objects, than you can simply wrap that with a CurationsContainerView.
```xml
<com.bazaarvoice.bvandroidsdk.CurationsContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/curationsContainerView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <com.bazaarvoice.bvandroidsdk.CurationsView
            android:id="@+id/curationsView1"
            android:layout_width="match_parent"
            android:layout_height="wrap_content">
            <LinearLayout
                android:orientation="horizontal"
                android:layout_width="match_parent"
                android:layout_height="90dp">
                    <ImageView
                        android:id="@+id/image"
                        android:layout_width="90dp"
                        android:layout_height="90dp"/>
                    <TextView
                        android:id="@+id/text"
                        android:layout_width="match_parent"
                        android:layout_height="90dp" />
            </LinearLayout>
        </com.bazaarvoice.bvandroidsdk.CurationsView>

        <com.bazaarvoice.bvandroidsdk.CurationsView
            android:id="@+id/curationsView2"
            android:layout_width="match_parent"
            android:layout_height="wrap_content">
            <LinearLayout
                android:orientation="horizontal"
                android:layout_width="match_parent"
                android:layout_height="90dp">
                    <ImageView
                        android:id="@+id/image"
                        android:layout_width="90dp"
                        android:layout_height="90dp"/>
                    <TextView
                        android:id="@+id/text"
                        android:layout_width="match_parent"
                        android:layout_height="90dp" />
            </LinearLayout>
        </com.bazaarvoice.bvandroidsdk.CurationsView>
        
    </LinearLayout>
    
</com.bazaarvoice.bvandroidsdk.CurationsContainerView>
```
