hackmusic studio
​just a simple 16 step music sequencer i built for the browser using vanilla js and the web audio api.
​why i made this
​normally im doing hardware stuff (like my custom Hackpad pcb) or coding games in Godot, but i wanted to try making something just for the browser. i wanted to see if u can make a music app without downloading big libraries or importing sound files.
​features
​16 step grid where u click notes  
​makes sound in real time using triangle waves cause they sound nice  
​8 notes that always fit together so u cant mess up the melody  
​i added gain ramps so the audio doesnt make weird clicking sounds  
​timing is actually accurate even if your browser is lagging
​change bpm from 80 to 180  
​dark mode UI with cool neon colors  
​how to use it
​u dont need node.js or a server for this.
​download the repo
​open index.html  
​click the boxes to draw a pattern  
​press start and change the bpm slider  
​or just click this link: https://dasher2801.github.io/Hackmusic-Studio/
​tech stuff
​the hardest part was the timing. javascript setInterval or setTimeout is pretty bad for music and lags easily.
​so i had to code a "lookahead scheduler". it schedules the notes a bit in advance directly on the AudioContext clock so it doesnt skip beats. the visual white box is synced but runs separate from the audio so it never ruins the rhythm.  
​made with html, css and a lot of vanilla js.hackmusic studio
​just a simple 16 step music sequencer i built for the browser using vanilla js and the web audio api.
​why i made this
​normally im doing hardware stuff (like my custom Hackpad pcb) or coding games in Godot, but i wanted to try making something just for the browser. i wanted to see if u can make a music app without downloading big libraries or importing sound files.
​features
​16 step grid where u click notes  
​makes sound in real time using triangle waves cause they sound nice  
​8 notes that always fit together so u cant mess up the melody  
​i added gain ramps so the audio doesnt make weird clicking sounds  
​timing is actually accurate even if your browser is lagging
​change bpm from 80 to 180  
​dark mode UI with cool neon colors  
​how to use it
​u dont need node.js or a server for this.
​download the repo
​open index.html  
​click the boxes to draw a pattern  
​press start and change the bpm slider  
​or just click this link: https://dasher2801.github.io/Hackmusic-Studio/
​tech stuff
​the hardest part was the timing. javascript setInterval or setTimeout is pretty bad for music and lags easily.
​so i had to code a "lookahead scheduler". it schedules the notes a bit in advance directly on the AudioContext clock so it doesnt skip beats. the visual white box is synced but runs separate from the audio so it never ruins the rhythm.  
​made with html, css and a lot of vanilla js.
