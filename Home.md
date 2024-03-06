Bab 1. Pengenalan Algoritma

*Penjelasan mengenai Binary search atau pencarian biner
Misalkan kita ingin mencari sebuah kata di dalam kamus tetapi kata tersebut dimulai dengan huruf K. Kita bisa membalik halaman mulai dari awal hingga mencapai huruf K, tapi kemungkinan besar kita akan berpikir untuk memulai dari halaman tengah karena kita mengetahui bahwa huruf K akan berada pada tengah halaman kamus. Hal ini disebut masalah pencarian. Binary search merupakan sebuah algoritma yang inputnya berupa list elemen yang diurutkan. Jika elemen yang kita cari berada pada list tersebut, maka binary search akan memberikan posisi dari elemen yang dicari, jika tidak ada maka binary search akan memberikan hasil null.

Ketika kita mencari suatu elemen menggunakan pencarian sederhana, maka dalam kemungkinan terburuk kita harus melihat setiap elemen yang ada. Jadi ketika kita memiliki list dengan 8 angka, maka kita harus memeriksa paling banyak 8 angka tersebut. Dalam binary search, kemungkinan terburuknya kita harus memeriksa elemen log. Untuk list dengan 8 elemen, log 8 = 3 karena 2^3 sama dengan 8. Jadi untuk list dengan 8 elemen, kita hanya harus melihat paling banyak 3 elemen


*Binary search pada Python
Pada Pyhton, posisi pertama memiliki index 0, posisi kedua memiliki index 1, posisi ketiga memiliki index 2, dan seterusnya. Akan terdapat fungsi binary search yang akan menerima dua parameter yang berisi sorted list (list terurut) dan sebuah item yang dicari. Jika item ada pada list tadi, maka fungsi itu akan mengembalikan posisi dari item tersebut. Pada setiap tahapan pencarian kita kan memantau posisi dari listnya

low = 0
high = len(list)-1

setiap interaksi. kita akan memeriksa elemen yang berada di tengah

mid = (low+high)/2
guess = list[mid]

Nilai mid akan secara otomatis dibulatkan kebawah jika (low+high) bukan bilangan bulat
Jika nilai dari guess terlalu rendah maka low perlu disesuaikan

if guess < item :
  low = mid + 1



Bab 2. Mengenal Running Time dan Big O Notation

Pada umumnya kita ingin memilih sebuah algoritma yang paking efisien, dimana kita selalu berusaha melakukan optimasi baik dalam hal waktu maupun ukuran. Jika kita kembali pada binary search, seberapa banyak waktu yang kita hemat dengan menggunakannya?. Pendekatan yang pertama adalah memeriksa setiap elemen, jadi jumlah tebakan maksimalnya sama dengan besarnya list dan hal ini disebut dengan waktu linier. Binary search berjalan dalam waktu logaritmik.

Big O Notation memberi tahu kita seberapa cepat suatu algoritma. Misalnya kita memliki list ukuran n, pencarian sederhana perlu memeriksa setiap elemen sehingga memerlukan langkah n. Run time dalam Big O Notation adalah O(n). Big O tidak memberi tahu kita kecepatan dalam hitunga detik, Big O Notation memungkinkan kita untuk membnadingkan jumlah operasi dan akan memberi tahu seberapa cepat algoritma berkembang. Binary search membutuhkan operasi log n untuk memeriksa list dengan ukuran n dan running time pada Big O Notation adalah O(log n)

Kecepatan sebuah algoritma tidak dihitung dalam satuan detik, melainkan diukur berdasarkan pertumbuhan dari jumlah operasinya. Mencari tahu seberapa cepat peningkatan dari run time dari suatu algoritma seiring dengan meningkatnya jumlah input. Run time dari algoritma diekspresikan menggunakan Big O Notation. O(log n) itu lebih cepat daripada O(n) dan perbedaan kecepatan ini akan semakin signifikan seiring dengan meningkatnya jumlah items.