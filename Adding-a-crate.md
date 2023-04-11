This requires knowledge of how to use git and GitHub.

1. Clone your index. ```git clone URL```
2. Create a branch. ```git checkout -b NAME```
3. Open the crates.json file.
4. Under the crates section add:
   ```json
   "": {
     "flags": "",
     "unsupported": "",
     "git": "",
     "bins": [
       ""
     ]
   }
   ```
5. Add the crate name (what it called on crates.io) to the first "".
6. ```flags``` are whatever flags that are needed to build the crate. EX: ```--no-default-features --features vendored-openssl```
7. ```unsupported``` is a comma separated list of targets that this crate cannot build on. EX: ```armv7-unknown-linux-gnueabihf,armv7-unknown-linux-musleabihf```
8. ```git``` is the git url to the repository of the crate. (This is not needed to build the crate, but it is good practice to)
9. ```bins``` are the names of the binaries that should be packages. (Exclude the .exe at the end if any) (If you cargo install the crate, at the end it will give you a list of executables)

   Ex: 
   ```json
   "bins": [
     "gix",
     "ein"
    ]
   ```
10. In the ```allowlist``` part of the crates.json file add the crate name. (The ```allowlist``` can also be a comma separated list of crates names if you are adding/testing multiple at a time) **(DO NOT LEAVE THE ```allowlist``` EMPTY, THIS WILL BUILD ALL CRATES LISTED IN THE FILE)**
11. (Optional) Add the crate and git url to the README under the **Crates** section.
12. Commit and push your changes. ```git commit -a -m "MESSAGE" && git push origin BRANCH_NAME```
13. ...