1.기본구성<br />
* 1.1 들여쓰기: Xcode 기본<br />
* 1.2 주석: //<br />
<br />

2.파일이름<br />
* 2.1 Prefix: NHT<br />
* 2.2 Method & Property: Coding guidelines for Cocoa 문서를 따름<br />
<br />

3.띄어쓰기<br />
* 3.1 함수명: method()<br />
* 3.2 codition & loop: <br />
    * if () {<br />
//<br />
} else if () {<br />
//<br />
}<br />
    * while () {<br />
//<br />
}<br />
    * for (int i; i < 5; i++) {<br />
//<br />
}<br />
    * switch () {<br />
  case //:<br />
    //<br />
    break;<br />
<br />
  default:<br />
    break;<br />
}<br />
* 3.3 연산자:
    * a = b<br />
    * a < b<br />

4.comment
* 클래스 :  @end // (Class name)

5.github usage<br />
* branch name: Ma-login or Ma-????
* commit message: [name/file] verb object version<br/>
    ex) [Ma/class] modify method(or property) v0.1
* merge 순서: 
    * git fetch upstream
    * git merge upstream/master
    * git checkout -b Ma-branch이름 <br />
(branch 만들고 체크아웃 따로 하려면<br />- git branch Ma-branch이름<br />- git checkout Ma-branch이름)
    * git rebase master<br />(주의! rebase는 한 번만 할 수 있으므로 branch를 매번 새로 만들어야 함!)
    * git add, commit, push origin Ma-taskbranch
    * 깃허브의 branch로 가서 new pull request

6.github usage (clone 부터)<br />
* branch name: Ma-login or Ma-????
* commit message: [name/file] verb object version<br/>
    ex) [Ma/class] modify method(or property) v0.1
* clone~merge 순서: 
    * git clone https://github.com/mamamoo-ios/NearHoneyTip.git
    * cd NearHoneyTip
    * git remote remove origin
    * git remote add upstream https://github.com/mamamoo-ios/NearHoneyTip.git
    * git remote add origin https://github.com/팀원깃헙ID/NearHoneyTip.git
    * git checkout -b Ma-branch이름 <br />
(branch 만들고 체크아웃 따로 하려면<br />- git branch Ma-branch이름<br />- git checkout Ma-branch이름)
    * git rebase master<br />(주의! rebase는 한 번만 할 수 있으므로 branch를 매번 새로 만들어야 함!)
    * git add, commit, push origin Ma-taskbranch
    * 팀원 깃허브의 branch로 가서 new pull request (자동 생성)