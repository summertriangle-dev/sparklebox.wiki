Key information is written inline.

```
    GET /api/v1/char_t/168
    
    {
      "result": [
        {
          "age": 20,
                ; If this is ridiculously high, index into category 6
                ; of text_data.
          "birth_day": 26,
          "birth_month": 2,
          "blood_type": 2002,
                ; Category 3 of text_data.
          "body_size_1": 86,
          "body_size_2": 57,
          "body_size_3": 86,
          "chara_id": 168,
          "constellation": 1005,
                ; Category 4 of text_data.
          "conventional": "Kurokawa Chiaki",
          "favorite": "クラシック鑑賞",
          "hand": 3001,
                ; Category 5 of text_data (subtract 3000 for index).
          "height": 163,
          "home_town": 12,
                ; Category 2 of text_data.
          "kana_spaced": "くろかわ ちあき",
          "kanji_spaced": "黒川 千秋",
          "model_bust_id": 2,
          "model_height_id": 2,
          "model_skin_id": 1,
          "model_weight_id": 0,
          "name": "黒川千秋",
          "name_kana": "くろかわちあき",
          "personality": 3,
          "spine_size": 1,
          "type": "cool",
                ; Any of "cool", "cute", "passion", "office"
                ; (last one reserved for Chihiro)
          "valist": [],
          "voice": "",
                ; Voice actress name (Japanese)
          "weight": 45
                ; If this is ridiculously high, index into category 6
                ; of text_data.
        }
      ]
    }
```