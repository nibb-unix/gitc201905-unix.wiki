## UNIX基本コマンド

P.12 ワイルドカード

誤) $ ls MG_mpos[1-3]*.fastq

正) $ ls MG_mpos_[1-3]*.fastq 

---

P.29 リダイレクションの例・入力

誤) 結果をname_list というファイルに保存

正) 結果をfasta_list というファイルに保存

---

p.38 実習27 メタキャラクタ 手順 2 

誤) $ cp ../ecoli.protein.fastq .

正) $ cp ../ecoli_protein.fastq .

---

p.43 実習30 SAMtoolsのインストール：コマンド実行部分

正） 

$ cd ~/data/1_unix

$ mv ~/Downloads/samtools-1.9.tar.bz2 unixtest または cp ~/Downloads/samtools-1.9.tar.bz2 unixtest

$ cd unixtest

$ tar jxvf samtools-1.9.tar.bz2

$ cd samtools-1.9


