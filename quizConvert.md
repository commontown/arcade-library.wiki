`quizConvert ( ctquiz : string ) : string`

* `ctquiz`: string specifying the quiz.
eg.
``` 
1.  What is Woofles?
A.        my cat
B.        my dog##
C.        my rabbit
D.        my fish

2.  What colour is he?
A.        [[image|https://go.dudu.town/skin/ca4/etitle/pic/icon-board.png]]
B.        [[image|https://go.dudu.town/skin/ca4/simmod/wordpop/pix/icon-gift-1.png]] black and brown
C.        brown and white##
D.        grey and black

3.  Where is his favourite place? [[audio|https://dd.ca4dev.url3.net/rs/fx/magic.mp3]]
A.        the house
B.        the garden [[audio|https://dd.ca4dev.url3.net/rs/fx/tingtang2.mp3]] [[image|https://go.dudu.town/skin/ca4/simmod/wordpop/pix/icon-gift-2.png]]
C.        the park
D.        the beach##
```
* Returns: an object of this format:
```
{
  "questions": [
    {
      "body": "What is Woofles?",
        "choices":[
          "my cat",
          "my dog",
          "my rabbit",
          "my fish"
        ]
    },
    {
      "body": "What colour is he?",
      "choices": [
        {
          "image": "https://go.dudu.town/skin/ca4/etitle/pic/icon-board.png"
        },
        {
          "image": "https://go.dudu.town/skin/ca4/simmod/wordpop/pix/icon-gift-1.png",
          "text": "black and brown"
        },
        "brown and white",
        "grey and black"
      ]
    },
    {
      "body": {
        "audio": "https://dd.ca4dev.url3.net/rs/fx/magic.mp3",
        "text": "Where is his favourite place?"
      },
      "choices":[
        "the house",
        {
          "audio": "https://dd.ca4dev.url3.net/rs/fx/tingtang2.mp3",
          "image": "https://go.dudu.town/skin/ca4/simmod/wordpop/pix/icon-gift-2.png",
          "text": "the garden"
        },
        "the park",
        "the beach"
      ]
    }
  ],
  "answers":["B","C","D"]
}
```
