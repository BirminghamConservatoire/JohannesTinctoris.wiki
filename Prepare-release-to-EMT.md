# Release to EMT

1. Make sure that beta version at master branch in BirminghamConservatoire/JohannesTinctoris is deployed successfully to gh-pages.
2. Check deployed beta version.
3. Prepare release at the dedicated branch in BirminghamConservatoire/JohannesTinctoris
    Pull request from **master** to **release**
4. Check **release**  
    * Is `.gitignore` okay?
    * Is `CNAME` there? (BC/JT:master doesn't have a CNAME)
    * If not, revert change...
    * Quick local build of release to gather some more courage...
5. Create Pull request from BC/JT:release to EMT/JT:master
6. Be brave and merge

