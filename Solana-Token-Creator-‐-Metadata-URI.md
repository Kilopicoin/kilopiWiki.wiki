Metadata URI field requires a correct https:// link to the Metadata of the token. The link should point directly to a json file that contains the metadata information properly. Here is an example : https://x472iy5hlllrmsgww2loesdm7wrixgk6rxtpqtrvhztd4gqh2nta.arweave.net/vz-kY6da1xZI1raW4khs_aKLmV6N5vhONT5mPhoH02Y

There are 2 main steps to handle the Metadata URI step;

1- Preparing the Metadata Json file.

There are 2 examples below. One of them is the simplest Metadata Json file and the other one is one of the most complex json files. The fields in the simple one is a must to fill. Json file can not contain less fields than this simple one. Adding more fields and making it complex is an option for the token creator. Please make your decision for the content of the Metadata Json file, create it on your desktop and be ready to upload it. ( myMetaData.json )<br>

P.S: <br>
To prepare the Metadata json file, you need a proper link to your token's logo. Please try to choose and option that can keep your logo nearly forever. <br>
Here are some optionsto upload your logo to; <br>
- Centralized Storage Providers like Google, Amazon, Microsoft etc.
- Decentralized Storage Providers like IPFS, Arweave etc.
- Your own servers.

Please do not forget that the link should forward to image file directly like in this example;
https://arweave.net/8UX6tPYHxOJPKtlnUvnDK9ziUSw2iyHUhNNG4DnNenU

Simplest Metadata Json File; <br>
///////// STARTS HERE <br>
{ <br>
  "name": "My Token", <br>
  "symbol": "MT", <br>
  "image": "https://arweave.net/your_image_hash", <br>
  "description": "A simple token on Solana." <br>
} <br>
///////// ENDS HERE <br>

Complex Metadata Json File; <br>
///////// STARTS HERE <br>
{ <br>
  "name": "My Awesome Token", <br>
  "symbol": "MAT", <br>
  "image": "https://arweave.net/your_image_hash", <br>
  "description": "This is a revolutionary token that will change the world!", <br>
  "seller_fee_basis_points": 500,  <br>
  "creators": [ <br>
    { <br>
      "address": "YOUR_CREATOR_ADDRESS_1", <br>
      "share": 60, <br>
      "verified": true  <br>
    }, <br>
    { <br>
      "address": "YOUR_CREATOR_ADDRESS_2", <br>
      "share": 40 <br>
    } <br>
  ], <br>
  "attributes": [ <br>
    { <br>
      "trait_type": "Category", <br>
      "value": "Utility" <br>
    }, <br>
    { <br>
      "trait_type": "Network", <br>
      "value": "Solana" <br>
    } <br>
  ], <br>
  "collection": { <br>
    "name": "My Awesome Token Collection" <br>
  }, <br>
  "properties": { <br>
    "files": [ <br>
      { <br>
        "uri": "https://arweave.net/your_other_file_hash", <br>
        "type": "video/mp4" <br>
      } <br>
    ], <br>
    "category": "utility" <br>
  }, <br>
  "external_url": "https://example.com", <br>
  "data": {  <br>
    "custom_field_1": "some value", <br>
    "custom_field_2": 42 <br>
  }, <br>
  "edition": 1, <br> 
  "background_color": "#ffffff", <br>

  "website": "https://example.com", <br>
  "twitter": "https://twitter.com/mytoken",<br>
  "telegram": "https://t.me/mytokenofficial",<br>
  "discord": "https://discord.gg/mytoken",<br>
  "instagram": "https://www.instagram.com/mytoken",<br>
  "medium": "https://medium.com/@mytoken",<br>
  "reddit": "https://www.reddit.com/r/mytoken",<br>
  "github": "https://github.com/mytoken",<br>

  "coingecko": "https://www.coingecko.com/en/coins/my-token",<br>
  "coinmarketcap": "https://coinmarketcap.com/currencies/my-awesome-token/",<br>

  "coingecko_id": "your-coingecko-id",<br>
  "coinmarketcap_id": "your-coinmarketcap-id",<br>

  "coingeckoId": "your-coingecko-id",<br>
  "coinmarketcapId": "your-coinmarketcap-id",<br>

  "team": [<br>
    {<br>
      "name": "John Doe",<br>
      "title": "CEO",<br>
      "bio": "Bio of John Doe",<br>
      "url": "https://example.com/team/john-doe",<br>
      "social": {  <br>
        "twitter": "https://twitter.com/johndoe" <br>
      }<br>
    },<br>
    {<br>
      "name": "Jane Smith",<br>
      "title": "CTO",<br>
      "bio": "Bio of Jane Smith",<br>
      "linkedin": "https://www.linkedin.com/in/janesmith"<br>
    }<br>
  ],<br>

  "privacy_policy": "https://example.com/privacy",<br>
  "terms_of_service": "https://example.com/terms"<br>
}<br>
///////// ENDS HERE <br>

2. Uploading it to a proper https address where the Metadata Json file can live forever.<br>

You can upload the json file wherever you prefer. Please try to choose and option that can keep the file nearly forever.<br>
Here are some options;<br>
- Centralized Storage Providers like Google, Amazon, Microsoft etc.<br>
- Decentralized Storage Providers like IPFS, Arweave etc.<br>
- Your own servers.<br>

Please do not forget that the link should forward to json file directly like in this example;<br>
https://x472iy5hlllrmsgww2loesdm7wrixgk6rxtpqtrvhztd4gqh2nta.arweave.net/vz-kY6da1xZI1raW4khs_aKLmV6N5vhONT5mPhoH02Y