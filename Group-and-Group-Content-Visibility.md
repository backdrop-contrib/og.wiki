One of the strengths of Organic Groups is limiting access to group content to members of that group. Configuring this can be a bit confusing at first. Here are the key concepts to understand. 

* You will need to first create a content type called Group of type = Group
* You will also need to create a content type called Group Content of type = Group Content

Then go to `/admin/config/group/fields` and create a Fields = Group Visibility on the Bundles = Group.

![image](https://user-images.githubusercontent.com/3144571/169196775-d5ee1c91-e8a3-473f-9c4e-84a71bc29b20.png)

And a Fields = Group Content Visibility on Bundles = Group Content

![image](https://user-images.githubusercontent.com/3144571/169197109-3435556f-bff3-40d0-8bd8-05fb308d596c.png)
