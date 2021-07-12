# Webhallen Product list example

This is the response from one of Webhallen's product list request. It's a json object containing a list of product information.  
The product Id:s are used to load their images dynamically, that's why no image address string is included. For example the first products GET address is <https://cdn.webhallen.com/images/product/323373?trim=&w=231>. Requests seem to get sent as you scroll the page so that images go into view.

## List from [Here](https://www.webhallen.com/se/category/15615-Komponenter?page=1&f=attributes%5E637-1-120%2Bmm)

```json
{
   "products": [
      {
         "id": 323373,
         "name": "Lian Li UNI FAN SL120 \/ PWM \/ A-RGB \/ 120mm \/ 3-pack - Vit",
         "price": {
            "price": "879.00",
            "currency": "SEK",
            "vat": 175.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 0,
            "supplier": null,
            "displayCap": "50",
            "1": 0,
            "orders": {
               "CL": {
                  "ordered": -10,
                  "status": 2
               }
            },
            "2": 1,
            "5": 1,
            "8": 4,
            "9": 1,
            "10": 1,
            "11": 1,
            "14": 1,
            "15": 1,
            "16": 1,
            "17": 1,
            "19": 1,
            "20": 3,
            "21": 1,
            "22": 1,
            "23": 1,
            "26": 1,
            "27": 1,
            "28": 1,
            "29": 0
         },
         "release": {
            "timestamp": 1597809600,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 8,
         "categoryTree": "Datorkomponenter\/Kylning\/Chassifl\u00e4kt",
         "regularPrice": {
            "price": "879.00",
            "currency": "SEK",
            "vat": 175.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.1",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Lian Li UNI FAN SL120 \/ PWM \/ A-RGB \/ 120mm \/ 3-pack - Vit",
         "subTitle": "Chassifl\u00e4kt",
         "minimumRankLevel": null,
         "manufacturer": {
            "id": 5073,
            "name": "Lian Li",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/www.lian-li.com\/",
            "visible": true
         }
      },
      {
         "id": 329550,
         "name": "Corsair iCUE H150i Elite Capellix \/ 360mm - Vit",
         "price": {
            "price": "1990.00",
            "currency": "SEK",
            "vat": 398,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 12,
            "supplier": null,
            "displayCap": 50,
            "1": 12,
            "2": 0,
            "5": 0,
            "8": 0,
            "9": 0,
            "10": 0,
            "11": 0,
            "14": 1,
            "15": 0,
            "16": 0,
            "17": 0,
            "19": 0,
            "20": 0,
            "21": 0,
            "22": 0,
            "23": 0,
            "26": 0,
            "27": 0,
            "28": 0,
            "29": 0
         },
         "release": {
            "timestamp": 1610600400,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 1,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1990.00",
            "currency": "SEK",
            "vat": 398,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "5.0",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Corsair iCUE H150i Elite Capellix \/ 360mm - Vit",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 4995,
            "name": "Corsair",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.corsair.com\/eu\/en\/",
            "visible": true
         }
      },
      {
         "id": 329549,
         "name": "Corsair iCUE H100i Elite Capellix \/ 240mm - Vit",
         "price": {
            "price": "1690.00",
            "currency": "SEK",
            "vat": 338,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 11,
            "supplier": null,
            "displayCap": 50,
            "1": 11,
            "2": 1,
            "5": 0,
            "8": 0,
            "9": 0,
            "10": 0,
            "11": 0,
            "14": 0,
            "15": 0,
            "16": 0,
            "17": 3,
            "19": 1,
            "20": 0,
            "21": 0,
            "22": 0,
            "23": 0,
            "26": 1,
            "27": 0,
            "28": 1,
            "29": 0
         },
         "release": {
            "timestamp": 1610600400,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 1,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1690.00",
            "currency": "SEK",
            "vat": 338,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "5.0",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Corsair iCUE H100i Elite Capellix \/ 240mm - Vit",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 4995,
            "name": "Corsair",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.corsair.com\/eu\/en\/",
            "visible": true
         }
      },
      {
         "id": 323145,
         "name": "Corsair H150i Elite Capellix \/ iCUE-RGB \/ 360mm",
         "price": {
            "price": "1899.00",
            "currency": "SEK",
            "vat": 379.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 0,
            "supplier": null,
            "displayCap": "50",
            "1": 0,
            "2": 0,
            "15": 1,
            "28": 0,
            "20": 0,
            "21": 0,
            "17": 0,
            "19": 0,
            "16": 0,
            "11": 0,
            "29": 0,
            "9": 0,
            "14": 0,
            "27": 0,
            "23": 0,
            "10": 0,
            "5": 3,
            "22": 0,
            "26": 0,
            "8": 0
         },
         "release": {
            "timestamp": 1600142400,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 2,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1899.00",
            "currency": "SEK",
            "vat": 379.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.5",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Corsair H150i Elite Capellix \/ iCUE-RGB \/ 360mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 4995,
            "name": "Corsair",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.corsair.com\/eu\/en\/",
            "visible": true
         }
      },
      {
         "id": 309681,
         "name": "Corsair QL120 \/ iCUE-RGB \/ PWM \/ 120mm \/ Svart \/ 3-pack - Startkit",
         "price": {
            "price": "1090.00",
            "currency": "SEK",
            "vat": 218,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 0,
            "supplier": null,
            "displayCap": "50",
            "1": 0,
            "2": 0,
            "5": 1,
            "8": 0,
            "9": 1,
            "10": 1,
            "11": 0,
            "14": 0,
            "15": 0,
            "16": 0,
            "17": 0,
            "19": 0,
            "20": 0,
            "21": 2,
            "22": 0,
            "23": 1,
            "26": 2,
            "27": 1,
            "28": 0,
            "29": 0
         },
         "release": {
            "timestamp": 1573707600,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 10,
         "categoryTree": "Datorkomponenter\/Kylning\/Chassifl\u00e4kt",
         "regularPrice": {
            "price": "1090.00",
            "currency": "SEK",
            "vat": 218,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.6",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Corsair QL120 \/ iCUE-RGB \/ PWM \/ 120mm \/ Svart \/ 3-pack - Startkit",
         "subTitle": "Chassifl\u00e4kt \/ 4-stift",
         "minimumRankLevel": null,
         "manufacturer": {
            "id": 4995,
            "name": "Corsair",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.corsair.com\/eu\/en\/",
            "visible": true
         }
      },
      {
         "id": 306418,
         "name": "ASUS ROG Strix LC \/ A-RGB \/ 360mm",
         "price": {
            "price": "2249.00",
            "currency": "SEK",
            "vat": 449.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 51,
            "supplier": null,
            "displayCap": "50",
            "1": 51,
            "2": 0,
            "15": 0,
            "28": 0,
            "20": 1,
            "21": 0,
            "17": 0,
            "19": 1,
            "16": 0,
            "11": 1,
            "29": 0,
            "9": 1,
            "14": 0,
            "27": 0,
            "23": 0,
            "10": 0,
            "5": 1,
            "22": 0,
            "26": 0,
            "8": 0
         },
         "release": {
            "timestamp": 1567569600,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 2,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "2249.00",
            "currency": "SEK",
            "vat": 449.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.0",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "ASUS ROG Strix LC \/ A-RGB \/ 360mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 2503,
            "name": "ASUS",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/www.asus.se",
            "visible": true
         }
      },
      {
         "id": 323141,
         "name": "Corsair H100i Elite Capellix \/ iCUE-RGB \/ 240mm",
         "price": {
            "price": "1490.00",
            "currency": "SEK",
            "vat": 298,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 0,
            "supplier": 41,
            "displayCap": "50",
            "1": 0,
            "orders": {
               "CL": {
                  "ordered": -10,
                  "status": 1
               }
            },
            "2": 0,
            "15": 0,
            "28": 0,
            "20": 0,
            "21": 0,
            "17": 0,
            "19": 0,
            "16": 0,
            "11": 0,
            "29": 0,
            "9": 0,
            "14": 0,
            "27": 0,
            "23": 0,
            "10": 0,
            "5": 0,
            "22": 0,
            "26": 0,
            "8": 0
         },
         "release": {
            "timestamp": 1600142400,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 2,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1490.00",
            "currency": "SEK",
            "vat": 298,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.0",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Corsair H100i Elite Capellix \/ iCUE-RGB \/ 240mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 4995,
            "name": "Corsair",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.corsair.com\/eu\/en\/",
            "visible": true
         }
      },
      {
         "id": 304769,
         "name": "ASUS ROG Strix LC \/ 360mm",
         "price": {
            "price": "1799.00",
            "currency": "SEK",
            "vat": 359.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 51,
            "supplier": null,
            "displayCap": "50",
            "1": 51,
            "2": 13,
            "15": 1,
            "28": 2,
            "20": 1,
            "21": 2,
            "17": 0,
            "19": 2,
            "16": 2,
            "11": 0,
            "29": 0,
            "9": 2,
            "14": 3,
            "27": 2,
            "23": 0,
            "10": 0,
            "5": 1,
            "22": 0,
            "26": 10,
            "8": 5
         },
         "release": {
            "timestamp": 1564632000,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 4,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1799.00",
            "currency": "SEK",
            "vat": 359.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.3",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "ASUS ROG Strix LC \/ 360mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 2503,
            "name": "ASUS",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/www.asus.se",
            "visible": true
         }
      },
      {
         "id": 299455,
         "name": "ASUS ROG Strix LC 240mm",
         "price": {
            "price": "1649.00",
            "currency": "SEK",
            "vat": 329.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 51,
            "supplier": null,
            "displayCap": "50",
            "1": 51,
            "2": 1,
            "15": 1,
            "28": 0,
            "20": 0,
            "21": 0,
            "17": 0,
            "19": 1,
            "16": 1,
            "11": 0,
            "29": 0,
            "9": 2,
            "14": 1,
            "27": 1,
            "23": 0,
            "10": 0,
            "5": 0,
            "22": 1,
            "26": 1,
            "8": 0
         },
         "release": {
            "timestamp": 1552885200,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 4,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "1649.00",
            "currency": "SEK",
            "vat": 329.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.3",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "ASUS ROG Strix LC 240mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 2503,
            "name": "ASUS",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/www.asus.se",
            "visible": true
         }
      },
      {
         "id": 292414,
         "name": "ASUS ROG Ryujin \/ AURA-RGB \/ 360mm",
         "price": {
            "price": "2249.00",
            "currency": "SEK",
            "vat": 449.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 51,
            "supplier": null,
            "displayCap": 50,
            "1": 51,
            "2": 0,
            "15": 0,
            "28": 0,
            "20": 0,
            "21": 1,
            "17": 0,
            "19": 0,
            "16": 0,
            "11": 0,
            "29": 0,
            "9": 0,
            "14": 0,
            "27": 0,
            "23": 0,
            "10": 0,
            "5": 0,
            "22": 0,
            "26": 0,
            "8": 0
         },
         "release": {
            "timestamp": 1538366400,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 12,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "2249.00",
            "currency": "SEK",
            "vat": 449.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "3.9",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "ASUS ROG Ryujin \/ AURA-RGB \/ 360mm",
         "subTitle": "AiO-kylare",
         "minimumRankLevel": null,
         "manufacturer": {
            "id": 2503,
            "name": "ASUS",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/www.asus.se",
            "visible": true
         }
      },
      {
         "id": 144910,
         "name": "Noctua NF-F12-PWM \/ 120mm",
         "price": {
            "price": "229.00",
            "currency": "SEK",
            "vat": 45.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 4,
            "supplier": null,
            "displayCap": "50",
            "1": 4,
            "2": 5,
            "5": 4,
            "8": 3,
            "9": 1,
            "10": 2,
            "11": 1,
            "14": 2,
            "15": 1,
            "16": 0,
            "17": 4,
            "19": 1,
            "20": 2,
            "21": 0,
            "22": 1,
            "23": 3,
            "26": 0,
            "27": 2,
            "28": 1,
            "29": 0
         },
         "release": {
            "timestamp": 1321506000,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 87,
         "categoryTree": "Datorkomponenter\/Kylning\/Chassifl\u00e4kt",
         "regularPrice": {
            "price": "229.00",
            "currency": "SEK",
            "vat": 45.8,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "4.6",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "Noctua NF-F12-PWM \/ 120mm",
         "subTitle": "Chassifl\u00e4kt \/ 4-stift",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 7059,
            "name": "Noctua",
            "takeoverUrl": null,
            "websiteUrl": "http:\/\/noctua.at\/",
            "visible": true
         }
      },
      {
         "id": 328005,
         "name": "NZXT Kraken Z53 \/ 240mm",
         "price": {
            "price": "2590.00",
            "currency": "SEK",
            "vat": 518,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "stock": {
            "web": 0,
            "supplier": null,
            "displayCap": 50,
            "1": 0,
            "orders": {
               "CL": {
                  "ordered": 12,
                  "status": 2
               }
            },
            "2": 0,
            "15": 0,
            "28": 0,
            "20": 0,
            "21": 0,
            "17": 1,
            "19": 0,
            "16": 0,
            "11": 0,
            "29": 0,
            "9": 0,
            "14": 0,
            "27": 1,
            "23": 0,
            "10": 0,
            "5": 0,
            "22": 0,
            "26": 1,
            "8": 0
         },
         "release": {
            "timestamp": 1605589200,
            "format": "Y-m-d"
         },
         "isFyndware": false,
         "reviewCount": 3,
         "categoryTree": "Datorkomponenter\/Kylning\/Processorkylare\/AiO-kylare",
         "regularPrice": {
            "price": "2590.00",
            "currency": "SEK",
            "vat": 518,
            "type": null,
            "endAt": "2021-10-12",
            "maxQtyPerCustomer": null
         },
         "fyndwareClass": null,
         "averageRating": {
            "rating": "3.7",
            "ratingType": "averageRating"
         },
         "energyMarking": null,
         "statusCodes": [],
         "mainTitle": "NZXT Kraken Z53 \/ 240mm",
         "subTitle": "AiO-kylare \/ 4-stift",
         "minimumRankLevel": 0,
         "manufacturer": {
            "id": 5348,
            "name": "NZXT",
            "takeoverUrl": null,
            "websiteUrl": "https:\/\/www.nzxt.com\/",
            "visible": true
         }
      }
   ],
   "totalProductCount": 171
}
```