**words**

- ```Despite(…에도 불구하고)``` its ```apparent(분명한, 누가 봐도 알 수 있는)``` simplicity, making static pages is a highly ```instructive(유익한)``` exercise, rich in ```implications(행동・결정이 초래할 수 있는 영향[결과])```—a perfect start for our ```nascent(초기의)``` application.

#### 3.1 Sample app setup
**words**
- make sure to take a look at the production logs to try to ```diagnose(진단하다)``` the problem

##### 3.2.1 Generated static pages
**words**
- Because Rails creates a ```substantial(상당한)``` number of ```auxiliary(보조의)``` files along with the controller
- that defines the ```correspondence(서신)``` between URLs and web pages
- These requests are less common than GET and POST since browsers are ```incapable(…을 할 수 없는)``` of sending them natively

**important**
- ```rails generate controller StaticPages home help```
- Box 3.1. Undoing things
  - ```$ rails generate controller StaticPages home help```
  - ```$ rails destroy  controller StaticPages home help```
  - ```$ bundle exec rake db:migrate```
  - ```$ bundle exec rake db:rollback```