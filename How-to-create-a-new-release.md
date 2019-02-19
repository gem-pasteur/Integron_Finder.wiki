
# how to create a new release
1. check that the version is up to date and tests are OK
   ```
   git pull
   python tests/run_tests.py -vv
   ```
1. create a new branch 
   ```
   git co -b branch_X.X.X
   ```
2. bump version 
   * in integron_finder.\_\_init\_\_.py
   * commit the file
3. generate the doc (html and pdf)
   ```
   cd doc
   make html
   make latexpdf
   ```
4. add new singularity file using the new release and add it to repos
   ```
   git add singularity/Singularity.X.X.X
   git commit -m "add singularity definition file for release X.X.X"
   ```
5. fix docker file using the new release
   ```
   git add docker/Dockerfile
   git commit -m "use release X.X.X in docker"
   ```
6. create a new tag
   ```
   git tag vX.X.X
   ```
7. create the source distribution `python setup.py sdist`
8. upload the new release
     * on pypy: 
       ```
       twine upload dist/intgeron_finder-x.x.x.tar.gz
       ```
     * on pypytest:
      ```
      twine upload --repository-url https://test.pypi.org/legacy/ dist/intgeron_finder-x.x.x.tar.gz
      ```
10. push the tag 
    ```
    git push origin <tag_name>
    ```
11. build and push the docker image 
    ``` 
        cd docker
        docker login --username=yourhubusername --email=youremail@company.com
        docker build -t integron_finder:tagname .
        docker push docker push gempasteur/integron_finder:tagname
    ```
12 check if Singularity image is building
   https://www.singularity-hub.org/collections/1314
