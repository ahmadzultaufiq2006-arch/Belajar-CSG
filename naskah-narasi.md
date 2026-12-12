# Naskah narasi video TBO Lab

Naskah ini sama dengan teks di file .vtt. Pakai bila ingin merekam suara sendiri atau memakai layanan text-to-speech.

## Video 1: Apa itu CSG (2:39)

[0:00] Halo, selamat datang di pembelajaran Teori Bahasa dan Otomata. Pada video pertama ini, kita akan membahas apa itu Context Sensitive Grammar, atau disingkat CSG.
[0:14] Dalam hierarki Chomsky, tata bahasa dibagi menjadi empat tingkat. Yang paling dalam adalah Tipe-3, yaitu tata bahasa regular.
[0:25] Di atasnya ada Tipe-2, yaitu tata bahasa bebas konteks, atau CFG.
[0:31] Lalu Tipe-1, yaitu tata bahasa peka konteks. Inilah CSG, topik kita hari ini.
[0:39] Dan yang paling luas adalah Tipe-0, tata bahasa tanpa batasan.
[0:45] Ide dasarnya sederhana. Pada CSG, sebuah non-terminal tidak boleh diganti begitu saja.
[0:52] Ia hanya boleh diganti bila berada pada konteks tertentu, yaitu diapit simbol-simbol di sebelah kiri dan kanannya.
[1:02] Bahasa yang dihasilkan oleh CSG disebut Context Sensitive Language, atau CSL.
[1:09] Bentuk umum aturan produksi CSG adalah alfa A beta menjadi alfa gamma beta.
[1:17] A adalah satu non-terminal yang akan diganti.
[1:21] Alfa dan beta adalah konteks kiri dan kanan. Keduanya boleh kosong, dan keduanya tetap ada setelah penggantian.
[1:31] Gamma adalah pengganti, berupa string terminal dan non-terminal yang tidak boleh kosong.
[1:39] Ada juga bentuk setara yang disebut non-contracting, yaitu u menjadi v.
[1:45] Syaratnya, panjang u tidak lebih dari panjang v. Artinya, string tidak pernah menyusut selama penurunan.
[1:54] Kedua bentuk ini menghasilkan kelas bahasa yang sama.
[2:00] Contoh klasik CSG adalah bahasa a pangkat n, b pangkat n, c pangkat n, dengan n lebih dari atau sama dengan satu.
[2:12] Misalnya abc, aabbcc, dan aaabbbccc. Jumlah a, b, dan c harus selalu sama.
[2:20] Bahasa ini tidak bisa dihasilkan oleh tata bahasa bebas konteks, tetapi bisa dihasilkan oleh CSG.
[2:29] Itulah pengenalan CSG. Pada video berikutnya, kita bandingkan CSG dengan Regular Grammar dan Context Free Grammar.

## Video 2: Bedanya dengan RG dan CFG (2:39)

[0:00] Selamat datang di video kedua. Kali ini kita membandingkan CSG dengan dua tata bahasa di bawahnya, yaitu Regular Grammar dan Context Free Grammar.
[0:14] Mulai dari Regular Grammar, Tipe-3. Aturannya paling sederhana: A menjadi a B, atau A menjadi a. Mesin pengenalnya Finite Automata, contoh bahasanya a b yang diulang.
[0:28] Naik ke Context Free Grammar, Tipe-2. Sisi kiri tetap satu non-terminal, tetapi sisi kanan boleh berupa string apa saja. Mesinnya Pushdown Automata, contohnya a pangkat n b pangkat n.
[0:44] Terakhir CSG, Tipe-1. Sisi kiri boleh berupa string dengan konteks. Mesinnya Linear Bounded Automata, contohnya a pangkat n b pangkat n c pangkat n.
[0:58] Perbedaan yang paling kentara ada di sisi kiri aturan.
[1:04] Pada RG dan CFG, sisi kiri hanya satu non-terminal, seperti A menjadi a B, atau A menjadi a A b.
[1:15] Pada CSG, sisi kiri bisa berisi beberapa simbol, misalnya C B menjadi B C. Aturan seperti ini tidak mungkin ada di CFG.
[1:28] Mari lihat bedanya dalam cara kerja. Pada CFG, aturan A menjadi gamma berlaku di mana pun A muncul, apa pun simbol di sekitarnya.
[1:41] Pada CSG, misalkan ada aturan a A menjadi a b. Pada string a A b, aturan ini boleh dipakai karena A didahului huruf a.
[1:54] Tetapi pada string c A b, aturan itu tidak bisa dipakai, karena A didahului huruf c. Itulah arti peka konteks.
[2:06] Hubungan ketiganya berbentuk himpunan bersarang. Setiap bahasa regular adalah bahasa bebas konteks.
[2:14] Dan setiap bahasa bebas konteks adalah bahasa peka konteks. Kebalikannya tidak berlaku.
[2:21] Semakin ke luar, semakin longgar bentuk aturannya, sehingga semakin kaya bahasa yang bisa diungkapkan.
[2:29] Sekarang kita sudah paham perbedaannya. Di video selanjutnya, kita lihat langsung bagaimana aturan produksi CSG bekerja.

## Video 3: Aturan Produksi (3:11)

[0:00] Selamat datang di video ketiga. Kita akan melihat bagaimana aturan produksi CSG bekerja, lewat tata bahasa untuk a pangkat n b pangkat n c pangkat n.
[0:15] Ini tata bahasanya. Dua aturan pertama membangun kerangka: sejumlah a, diikuti B dan C dalam jumlah yang sama.
[0:26] Aturan C B menjadi B C adalah aturan peka konteks. Ia menukar urutan, sehingga semua B berkumpul di depan semua C.
[0:37] Aturan a B menjadi a b dan b B menjadi b b mengubah B menjadi terminal b, tetapi hanya bila B didahului a atau b.
[0:51] Begitu pula b C menjadi b c, dan c C menjadi c c. C baru boleh menjadi c bila didahului b atau c.
[1:05] Mari turunkan string a a b b c c. Kita mulai dari simbol awal S.
[1:13] Terapkan S menjadi a S B C.
[1:18] Terapkan S menjadi a B C. Sekarang ada dua a di depan, dan B C B C di belakang.
[1:29] Aturan C B menjadi B C menukar posisi, sehingga semua B berada sebelum semua C.
[1:37] Aturan a B menjadi a b. B pertama berubah menjadi terminal karena didahului a.
[1:45] Aturan b B menjadi b b. B kedua ikut berubah karena didahului b.
[1:53] Aturan b C menjadi b c. C pertama berubah karena didahului b.
[2:00] Terakhir, c C menjadi c c. Turunan selesai dan kita mendapatkan a a b b c c.
[2:10] Perhatikan bagaimana konteks memaksa urutan yang benar. Pada a a B C B C, kita belum bisa memakai b C menjadi b c, karena belum ada b di sebelah kiri C.
[2:27] Setelah B pertama menjadi b, barulah aturan b B menjadi b b bisa dipakai. Jadi, C tidak bisa menjadi terminal terlalu dini.
[2:41] Terakhir, periksa syarat non-contracting. Pada setiap aturan, panjang ruas kiri tidak lebih besar dari panjang ruas kanan.
[2:50] Jadi string tidak pernah menyusut, dan itu menjamin tata bahasa ini memang sebuah CSG.
[2:59] Sekarang kita tahu cara kerja aturan produksinya. Di video terakhir, kita kenali mesin yang mengenali bahasa ini, yaitu Linear Bounded Automata.

## Video 4: Linear Bounded Automata (2:21)

[0:00] Selamat datang di video terakhir. Kita akan mengenal Linear Bounded Automata, atau LBA, mesin yang mengenali bahasa peka konteks.
[0:12] Untuk mengenali bahasa peka konteks, kita butuh mesin yang lebih kuat dari pushdown automata. Kandidat pertama adalah Turing Machine, mesin dengan pita tak terbatas.
[0:25] Tetapi Turing Machine justru terlalu kuat. Ia mengenali bahasa Tipe-0, yang lebih luas dari bahasa peka konteks.
[0:36] Jawabannya adalah Linear Bounded Automata. LBA adalah Turing Machine yang pitanya dibatasi sepanjang input.
[0:44] Pita diapit penanda kiri dan penanda kanan, dan kepala baca tidak boleh melewatinya.
[0:52] Lihat simulasinya. Kepala baca mulai dari sel pertama dan bergerak ke kanan, di atas input a a b b c c.
[1:04] Ketika mencapai penanda kanan, kepala tidak bisa maju lagi. Ia hanya bisa kembali ke kiri.
[1:12] Begitu pula di penanda kiri. Karena itu, memori yang dipakai LBA sebanding dengan panjang inputnya.
[1:22] Mengapa LBA cocok untuk CSG? Karena aturan CSG tidak pernah memperpendek string.
[1:29] Pada turunan a a b b c c tadi, panjang bentuk kalimat hanya naik dari satu menjadi enam, lalu tetap, dan tidak pernah melebihi panjang string akhir.
[1:44] Karena itu, untuk memeriksa sebuah string, mesin cukup bekerja di dalam pita sepanjang string tersebut.
[1:53] LBA melengkapi pasangan dalam hierarki Chomsky. Tata bahasa regular dikenali Finite Automata, dan bebas konteks dikenali Pushdown Automata.
[2:04] Tata bahasa peka konteks dikenali Linear Bounded Automata, dan tanpa batasan dikenali Turing Machine.
[2:12] Terima kasih sudah belajar bersama. Sekarang, uji pemahamanmu lewat kuis interaktif di halaman ini.
