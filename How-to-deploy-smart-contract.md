Writing down the following codes on the terminal to enter into the virtual remote terminal

`binshuaideMacBook-Pro:~ binshuaiwang$ cd Projects/ecs251/`

`binshuaideMacBook-Pro:ecs251 binshuaiwang$ vagrant ssh`

Now we have entered into the virtual remote terminal and aim to get into miner-2

`1.vagrant@ubuntu-bionic:~$ login_m2`

`2.root@miner-2:~# geth attach`

Now we can use the following sentences to control m2

`eth.accounts`

`personal.unlockAccount(eth.accounts[2])`

(continuously)


