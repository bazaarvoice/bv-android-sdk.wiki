### Posting Custom Curations Content

Before you begin make sure you have visited [Curations Home](./Curations) to learn about Curations and for instructions on proper installation and configuration.

>**This page will only cover building a request with custom parameters. For a detailed working example please refer to our [Example Application](./Examples)**

####Example usage of Curations Custom Post

```java 
//Create a BVCurations Instance
BVCurations curations = new BVCurations(); 

//Create a List of group names to post to
List<String> groups = new LinkedList<>();
groups.add("GROUP_NAME");

//Use the CurationsAuthor.Builder to construct an author with required alias and nickname fields
//and optional fields
CurationsAuthor author = new CurationsAuthor.Builder("ALIAS", "NICKNAME").build();

//Create a List of tags you'd like to give to your custom post
List<String> tags = new ArrayList<>();
tags.add("tag1");
tags.add("tag2");

List<CurationsLink> links = new ArrayList<>();
links.add(new CurationsLink("VALID LINK 1"));
links.add(new CurationsLink("VALID LINK 2"));

List<CurationsPhoto> photos = new ArrayList<>();
photos.add(new CurationsPhoto("VALID PHOTO URL 1"));
photos.add(new CurationsPhoto("VALID PHOTO URL 2"));

//If you have an image you'd like to post you can pass it into the request
Bitmap chosenBmp = null;

//Build your request with requires CurationsAuthor, List of Groups, and post text.
//Add options parameters as well
CurationsPostRequest request = new CurationsPostRequest.Builder(author, groups, "TEXT") //required params
                //Optional Params
                //                .bitmap(chosenBmp)
                //                .place("HUMAN READABLE PLACE HERE such as 'Austin, TX'")
                //                .tags(tags)
                //                .teaser("YOU TEASER HERE")
                //                .permalink("DESIRED PERMALINK HERE")
                //                .links(links)
                //                .photos(photos)

                .build();

//Use curations instance to send post request
//and provide a callback to handle successful/unsuccessful requests
curations.postContentToCurations(request, this);

```