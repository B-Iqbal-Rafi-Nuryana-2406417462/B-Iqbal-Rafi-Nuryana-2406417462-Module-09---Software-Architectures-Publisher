1. How much data your publisher program will send to the message broker in one
run?
publisher akan mengirimkan 5 (lima) buah pesan/event ke message broker dalam satu kali jalan (run).

2. The url of: “amqp://guest:guest@localhost:5672” is the same as in the subscriber
program, what does it mean?
URL yang sama persis itu artinya program publisher dan subscriber sama-sama terhubung ke server message broker (RabbitMQ) yang sama di komputer lokal. Ibaratnya, publisher itu orang yang masukin surat ke sebuah kotak pos, nah subscriber itu orang yang mau baca suratnya. Biar suratnya sampai, mereka berdua harus tahu alamat kotak pos yang sama, kan? Makanya alamat koneksi (URL), username, password, dan port-nya harus sama persis supaya mereka bisa saling berkomunikasi!

![Running Rabbit](image.png)

![Sending and Processing event](image-1.png)

![Monitoring chart based on publisher](image-2.png)