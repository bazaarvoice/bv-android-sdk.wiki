##Curations Display Example Usage
>**NOTE:** This tutorial assumes you have created a new project with a single empty Activity MainActivity.java and have successfully [installed and configured](../Curations) the BVSDK Curations Module.

###Dependencies
This tutorial app has a dependency on [Picasso](http://square.github.io/picasso/) for asynchronous image loading and caching. 

This can included by add Picasso to your App's **build.gradle** file as follows

```gradle
apply plugin: 'com.android.application'

android {
    compileSdkVersion 23
    buildToolsVersion "23.0.2"

    defaultConfig {
        applicationId "com.example.bazaarvoice.curationsexample"
        minSdkVersion 15
        targetSdkVersion 23
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    ...
    compile 'com.squareup.picasso:picasso:2.5.2'
    ...
}
```

This tutorial will take a step-by-step approach to leverage the Curations Module to create a horizontal scrolling RecyclerView that displays Curations content. We will also using the Curations module to easily capture user interactions and other analytic events from the RecyclerView. 

[[/imgs/curations_tut_final.png]]

###Getting Curations Feed
1. Let's start by adding a `CurationsRecyclerView` to our MainActivity layout xml. Using the provided `CurationsRecyclerView` will allow for automatic analytic events to be sent. 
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
1. In MainActivity let's set a `LinearLayoutManager` with Horizontal orientation for our `CurationsRecyclerView`. We will then use the `CurationsRecyclerView` to get the Curations feed. We will create a simple request to get up to 20 `CurationsFeedItem` that contain photos from all groups. We will also have our activity implement `CurationsFeedCallback` and stub the success/failure callback methods.
    ```java

public class MainActivity extends AppCompatActivity implements CurationsFeedCallback {

    private DemoAdapter curationsDemoAdapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        final CurationsRecyclerView recyclerView = (CurationsRecyclerView)          
        findViewById(R.id.curations_custom_list);


        LinearLayoutManager layoutManager = new LinearLayoutManager(getApplicationContext(), LinearLayoutManager.HORIZONTAL, false);
        recyclerView.setLayoutManager(layoutManager);

        ArrayList<String> groups = new ArrayList<>();
        groups.add("__all__");
        CurationsFeedRequest request = new CurationsFeedRequest.Builder(groups)
                .limit(20)
                .hasPhoto(true)
                .build();

        recyclerView.getCurationsFeedItems(request, "MainGrid", this);
    }

    @Override
    public void onSuccess(List<CurationsFeedItem> list) {

    }

    @Override
    public void onFailure(Throwable throwable) {

    }
    ```

###Creating DemoAdapter and Display Curations Content
Next we will create the RecyclerView.Adapter and View that will display the Curations content.

1. First, create a new java file and let's name it DemoAdapter. 
    
    [[/imgs/curations_tut_create_adapter.png]]
    We'll have it extend RecyclerView.Adapter, stub out the required methods, and add a property with setter to hold the List of `CurationFeedItem` and update the UI when set.
    ```java
package com.example.bazaarvoice.curationsexample;

import android.support.v7.widget.RecyclerView;
import android.view.ViewGroup;

    class DemoAdapter extends  RecyclerView.Adapter<RecyclerView.ViewHolder> {

        private List<CurationsFeedItem> feedItems = new ArrayList<>();

        @Override
        public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
            return null;
        }

        @Override
        public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
        
        }

        @Override
        public int getItemCount() {
            return 0;
        }

       public void setFeedItems(List<CurationsFeedItem> feedItems) {
          this.feedItems = feedItems;
          notifyDataSetChanged();
       }
}
    ```
1. Next, let's create a new XML layout file called `demo_curations_row.xml` for the view that will display a single photo from a `CurationsFeedItem`. 

    [[/imgs/curations_tut_create_xml.png]]

    You'll notice that the top level element is a `CurationsView`. This works with the `CurationsRecyclerView` to automatically provide analytic events. 

    ```xml
<?xml version="1.0" encoding="utf-8"?>
<com.bazaarvoice.bvandroidsdk.CurationsView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="345dp"
    android:layout_height="345dp"
    android:id="@+id/demoCurationsRow">
    <RelativeLayout
        android:gravity="center"
        android:paddingLeft="3dp"
        android:paddingRight="3dp"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <ImageView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:adjustViewBounds="true"
            android:scaleType="centerCrop"
            android:id="@+id/demoCurationsRowImageView"
            android:layout_centerHorizontal="true" />
    </RelativeLayout>
</com.bazaarvoice.bvandroidsdk.CurationsView>
    ```
1. Back in your DemoAdapter lets define a RecyclerView.ViewHolder subclass and call it DemoViewHolder. This class will be used to implement RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType).

    ```java 

class DemoAdapter extends RecyclerView.Adapter<RecyclerView.ViewHolder> {

...
        private class DemoViewHolder extends RecyclerView.ViewHolder {
            public ViewGroup row;
            public ImageView curationsImageView;
 
            public DemoViewHolder(View itemView) {
                super(itemView);
                row = (ViewGroup) itemView;
                curationsImageView = (ImageView) itemView.findViewById(R.id.demoCurationsRowImageView);
            }
    ```

1. Next, we will use our newly created view in our DemoAdapter to display curations photos. Still in your DemoAdapter class lets implement the stubbed methods. We will simply inflate a View using demo_curations_row.xml and return a new DemoViewHolder instantiated using the inflated View
    ```java
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {

        View rawCurationsRow = LayoutInflater.from(parent.getContext()).inflate(R.layout.demo_curations_row, parent, false);
        return new DemoViewHolder(rawCurationsRow);
    }
    ``` 

1. Let's populate the row with the image from the corresponding CurationFeedItem. We will use Picasso to asynchronously load and cache images from a remote URL. **Don't** forget to set the call CurationsView.setCurationsFeedItem. This is required to capture property analytics

    ```java
    @Override
    public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
  CurationsFeedItem feedItem = feedItems.get(position);

        DemoViewHolder viewHolder = (DemoViewHolder) holder;

        CurationsView view = (CurationsView) viewHolder.row;
        view.setCurationsFeedItem(feedItem); //Must set for proper analytics

        CurationsPhoto firstPhoto = feedItem.getPhotos().get(0);

        Context curationsImageViewContext = viewHolder.curationsImageView.getContext();
        String firstPhotoUrl = firstPhoto.getImageServiceUrl();

        Picasso.with(curationsImageViewContext)
                .load(firstPhotoUrl)
                .into(viewHolder.curationsImageView);
    }
    ```

1. Lastly, we return the size of our feedItems List in getItemCount() to let RecyclerView how many rows to display

```java
    @Override
    public int getItemCount() {
        return feedItems.size();
    }
```
###Display Curations Feed with your DemoAdapter
1. The last part is to go back to our MainActivity and give our RecyclerView a new DemoAdapter and give that Adapter the List of CurationsFeedItem.


```java

public class MainActivity extends AppCompatActivity {

    private DemoAdapter curationsDemoAdapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);


        final CurationsRecyclerView recyclerView = (CurationsRecyclerView) 
findViewById(R.id.curations_demo_list);

        LinearLayoutManager layoutManager = new LinearLayoutManager(getApplicationContext(), LinearLayoutManager.HORIZONTAL, false);
        recyclerView.setLayoutManager(layoutManager);

        this.curationsDemoAdapter = new DemoAdapter();
        recyclerView.setAdapter(this.curationsDemoAdapter);

        ArrayList<String> groups = new ArrayList<>();
        groups.add("__all__");
        CurationsFeedRequest request = new CurationsFeedRequest.Builder(groups)
                .limit(20)
                .hasPhoto(true)
                .build();

        recyclerView.getCurationsFeedItems(request, "MainGrid", new CurationsFeedCallback() {
            @Override
            public void onSuccess(List<CurationsFeedItem> feedItems) {
                curationsDemoAdapter.setFeedItems(feedItems);
            }

            @Override
            public void onFailure(Throwable throwable) {
            }
        });
    }
}
```
###Run your app and you should have a horizontal carousel loading Curations photos for your Client ID