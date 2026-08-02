

# TFT (Teamfight Tactics) Assistant
---
Based on a genetic algorithm, automatically recommends optimal team compositions based on your current champions.

Since I don't play as frequently and am not fully familiar with all tribal synergies, the weights are defaulted to equal values.

If new synergies are introduced, modifications will be needed in the code (currently compatible with version 9.20).

---
First, download the data folder into the program directory. (File updates are required when new champions are added in version updates. A web scraper script is provided, or you can manually edit the file contents.)

For IDE users, you can simply change the parameters in the main() function at the end.

Additionally, a command-line (cmd) version has been created for users unfamiliar with Python. Input the champions you want to use, separated by spaces.

However, for the sake of input convenience, the genetic algorithm parameters cannot be modified and will use the default values.

---
It finishes running in about 5 seconds, so it won't delay your gameplay.

---
### 2019/9/29 Adapted for version 9.19
Added Broomhandle synergy pairing feature

### 2019/10/21 Adapted for version 9.20

Optimized results are as follows (9.19)
CMD:
![ori](https://raw.githubusercontent.com/zzzzzzhang/LOL-ydzy/master/figure/figure_cmd.png)
IDE (Jupyter Notebook):
![ori](https://raw.githubusercontent.com/zzzzzzhang/LOL-ydzy/master/figure/figure_ide.png)
