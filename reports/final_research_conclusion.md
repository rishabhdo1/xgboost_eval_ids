# Final XGBoost Attack Performance Ranking

Dataset                     Attack  Precision   Recall  F1 Score
 CICIDS                 Heartbleed   1.000000 1.000000  1.000000
    NSL                      mscan   1.000000 1.000000  1.000000
    NSL                      smurf   1.000000 1.000000  1.000000
    NSL                       back   1.000000 1.000000  1.000000
    NSL                      xlock   1.000000 1.000000  1.000000
    NSL               processtable   1.000000 1.000000  1.000000
    NSL                        pod   1.000000 1.000000  1.000000
    NSL                       perl   1.000000 1.000000  1.000000
    NSL                  snmpguess   1.000000 1.000000  1.000000
    NSL                      named   1.000000 1.000000  1.000000
 CICIDS                     BENIGN   1.000000 1.000000  1.000000
    NSL              snmpgetattack   1.000000 1.000000  1.000000
 CICIDS                FTP-Patator   1.000000 1.000000  1.000000
    NSL                       land   1.000000 1.000000  1.000000
 CICIDS                SSH-Patator   1.000000 1.000000  1.000000
 CICIDS                     BENIGN   1.000000 1.000000  1.000000
 CICIDS                     BENIGN   0.999960 1.000000  0.999980
 CICIDS                     BENIGN   0.999918 0.999973  0.999945
 CICIDS                     BENIGN   0.999878 0.999959  0.999919
 CICIDS                     BENIGN   0.999815 1.000000  0.999908
 CICIDS                       DDoS   0.999961 0.999844  0.999902
    NSL                    neptune   0.999891 0.999891  0.999891
 CICIDS                   PortScan   0.999945 0.999835  0.999890
 CICIDS                     BENIGN   0.999790 0.999947  0.999869
 CICIDS                     BENIGN   0.999856 0.999880  0.999868
 CICIDS                   DoS Hulk   0.999711 0.999711  0.999711
    NSL                     normal   0.998896 0.999610  0.999253
 CICIDS              DoS GoldenEye   0.997570 0.998055  0.997813
    NSL                   teardrop   1.000000 0.994444  0.997214
    NSL                    apache2   1.000000 0.993243  0.996610
 CICIDS              DoS slowloris   0.998136 0.994429  0.996279
    NSL               guess_passwd   0.996109 0.996109  0.996109
    NSL                  portsweep   1.000000 0.990228  0.995090
 CICIDS                        Bot   0.997429 0.992327  0.994872
 CICIDS           DoS Slowhttptest   0.994269 0.995220  0.994744
    NSL                    ipsweep   0.990437 0.994513  0.992471
    NSL                   mailbomb   0.983333 1.000000  0.991597
    NSL                warezmaster   0.984615 0.994819  0.989691
   UNSW                    Generic   0.997756 0.981739  0.989683
    NSL                       nmap   0.987220 0.987220  0.987220
    NSL                warezclient   0.972678 1.000000  0.986150
    NSL                 httptunnel   1.000000 0.962963  0.981132
    NSL                      satan   0.969629 0.988532  0.978989
   UNSW                     Normal   0.965636 0.981989  0.973744
    NSL            buffer_overflow   0.818182 0.900000  0.857143
   UNSW             Reconnaissance   0.916347 0.767334  0.835246
 CICIDS               Infiltration   1.000000 0.714286  0.833333
   UNSW                    Fuzzers   0.868531 0.768406  0.815406
    NSL                   sendmail   1.000000 0.666667  0.800000
    NSL                      xterm   1.000000 0.666667  0.800000
 CICIDS   Web Attack � Brute Force   0.721557 0.819728  0.767516
    NSL                    rootkit   1.000000 0.600000  0.750000
   UNSW                   Exploits   0.658314 0.867378  0.748522
    NSL                      saint   0.829787 0.609375  0.702703
 CICIDS Web Attack � Sql Injection   1.000000 0.500000  0.666667
    NSL                       imap   1.000000 0.500000  0.666667
   UNSW                  Shellcode   0.626168 0.665563  0.645265
   UNSW                      Worms   0.545455 0.514286  0.529412
    NSL                         ps   1.000000 0.333333  0.500000
   UNSW                        DoS   0.443756 0.284622  0.346806
 CICIDS           Web Attack � XSS   0.402299 0.267176  0.321101
   UNSW                   Analysis   0.737288 0.162617  0.266462
   UNSW                   Backdoor   0.676768 0.143777  0.237168
    NSL                  ftp_write   0.000000 0.000000  0.000000
    NSL                        spy   0.000000 0.000000  0.000000
    NSL                 loadmodule   0.000000 0.000000  0.000000
    NSL                   multihop   0.000000 0.000000  0.000000
    NSL                        phf   0.000000 0.000000  0.000000
    NSL                  sqlattack   0.000000 0.000000  0.000000
    NSL                     xsnoop   0.000000 0.000000  0.000000
    NSL                   udpstorm   0.000000 0.000000  0.000000
    NSL                       worm   0.000000 0.000000  0.000000

# Final Research Conclusion
- Best performing dataset: CICIDS (F1=0.9993)
- Worst performing dataset: UNSW (F1=0.8600)
- Best detected attack: Heartbleed from CICIDS (F1=1.0000)
- Hardest attack to classify: worm from NSL (F1=0.0000)
- Average Precision: 0.8205
- Average Recall: 0.7583
- Average F1 Score: 0.7768
- Average Accuracy: 0.9799
- Fastest training dataset: CICIDS (3.4785s)
- Fastest prediction dataset: CICIDS (0.0356s)