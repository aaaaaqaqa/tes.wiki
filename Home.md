# Welcome to the eva-kyushu wiki!

## Register on Instargam Developer

- Firstly, go to [instagram developer](https://www.instagram.com/developer/clients/register/) and register a new client
- Input all required information but the 'Valid redirect URIs' field must be filled with these values:
```bash
http://kyushunow.com/wp-admin/admin.php?page=instagram_settings
http://kyushunow.com/image-detail/
```
- Then you will see the registered infromation like below example picture:

![Instagram API](https://github.com/EvolableAsiaDevelopment/eva-kyushu/blob/instagram-api/_/instagramAPI.png?raw=true)

- Copy CLIENT ID and CLIENT SECRET

## Input the Instagram parameters into Kyushu admin panel

- Then login into Kyushu admin panel
- Navigate to Appearance > Customize
- In the INSTAGRAM section, paste the copied information into Client ID and Client secret text field and input Hashtag text field
- Save the changes