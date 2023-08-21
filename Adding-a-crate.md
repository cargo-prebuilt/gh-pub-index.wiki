This requires knowledge of how to use git and GitHub.

1. Clone your index. ```git clone URL```
2. Create a branch. ```git checkout -b NAME```
3. Copy the ```_crate.toml.tmpl``` file under ```crates``` and make a new file called ```$CRATE.toml``` also under ```crates```. (You can name the toml file anything, but it must end with .toml)
4. Fill out the info needed and delete any target flags you do not need. (See [CRATES](https://github.com/cargo-prebuilt/index/tree/main/crates) for examples)
5. Under ```pr/_allowlist``` add the crate id. This will allow github actions to test that crate.
6. Add ```- [$CRATE]($GIT_URL)``` to the README.
7. Push and then open a pull request on that branch. This will run the build process.
8. Fix any build problems then merge into 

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
13. Go back to GitHub and click on the **Pull requests** tab.
14. Open a **New pull request** with the base branch as ```main``` and the compare branch as ```BRANCH_NAME```, and click **Create pull request**.
15. With the pull request created go back to the **Actions** tab and wait for the crate to be built.
    - If the crate fails to build, fix it by adding the failed targets to unsupported or change the flags.
16. With your crate built, go ahead and merge your pull request and you can safely delete the branch you created.
17. The action to build the crate should now run and put it under the tag/release CRATE-VERSION.
18. To download the crate with cargo-prebuilt run ```cargo prebuilt --index=gh-pub:github.com/USER/REPO CRATE```