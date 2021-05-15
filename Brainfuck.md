### 環境
- bf, BFI, bff は https://kimiyuki.net/blog/2016/03/21/brainfuck-on-services/ に詳しい
- esotope
  - https://github.com/lifthrasiir/esotope-bfc
  - [esolang-box](https://github.com/hakatashi/esolang-box) の Brainfuck (esotope) はこれです。
  - セルは 8-bit
  - EOF は 255
  - wrap-around
  - 負番地への読み書き可

### ビジュアライザ・デバッガ
- [Brainfuck Visualizer](https://fatiherikli.github.io/brainfuck-visualizer/)
- [オンラインBrainf*ckデバッガ](http://moon.kmc.gr.jp/~prime/brainf_ck/env/)
- [Brainf**k インタープリタ](https://azisava.sakura.ne.jp/js/bf/)

### アルゴリズム集
- [Brainfuck algorithms - Esolang](https://esolangs.org/wiki/Brainfuck_algorithms)
- [Brainfuck constants - Esolang](https://esolangs.org/wiki/Brainfuck_constants)

### 注意点
- esotope は「最適化された C 言語に変換する」という方式を取っているのですが、この最適化の際に変な挙動をすることがたまにあります。疑わしい場合はディスアセンブル結果を見てください。

### 過去のコード
- [第1回esolang陣取り大会](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC1%E5%9B%9Eesolang%E9%99%A3%E5%8F%96%E3%82%8A%E5%A4%A7%E4%BC%9A-WriteUp#brainfucksatos)
- [第3回コードゴルフ大会](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC3%E5%9B%9E%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B4%E3%83%AB%E3%83%95%E5%A4%A7%E4%BC%9A-WriteUp#brainfck-satos___jp)
- 第4回コードゴルフ大会
  - [Brainfuck (BFI)](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC4%E5%9B%9E%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B4%E3%83%AB%E3%83%95%E5%A4%A7%E4%BC%9A-WriteUp#brainfuck-bfi-akouryy1)
  - [Brainfuck (esotope)](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC4%E5%9B%9E%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B4%E3%83%AB%E3%83%95%E5%A4%A7%E4%BC%9A-WriteUp#brainfuck-esotope-satos___jp)
- [第5回東大京大コードゴルフ大会](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC5%E5%9B%9E%E6%9D%B1%E5%A4%A7%E4%BA%AC%E5%A4%A7%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B4%E3%83%AB%E3%83%95%E5%A4%A7%E4%BC%9A-Writeup#brainfuck-esotope-sio_tet-satos___jp-110-bytes)
- [第6回東大京大コードゴルフ大会](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC6%E5%9B%9E%E6%9D%B1%E5%A4%A7%E4%BA%AC%E5%A4%A7%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B4%E3%83%AB%E3%83%95%E5%A4%A7%E4%BC%9A-Writeup#brainfuck-esotope-n4o847-30-bytes)
- [第7回Esolang Codegolf Contest Writeup](https://github.com/hakatashi/esolang-battle/wiki/%E7%AC%AC7%E5%9B%9EEsolang-Codegolf-Contest-Writeup#brainfuck-esotope-angel_p_57-99-bytes)

### その他
- [Brainf*ck Advent Calendar 2019 - Adventar](https://adventar.org/calendars/4164)
