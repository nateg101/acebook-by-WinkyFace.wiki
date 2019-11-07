# Testing Time Dependencies

* A key requirement of our project was that users could update their posts within 10 minutes of creating one, but not after that. 
* Testing this feature requires us to mock the time that a post was created and also mock the time that a user tries to press the update button. 
* As a group we hadn't had much experience with mocking time in RSpec/Capybara feature tests. 
* However, the gem `Timecop` - see [here](https://github.com/travisjeffery/timecop) is very useful.

* From this we created the below test, which set a time, froze it, allowed for submitting a post and then changing and freezing the time when looking to edit the post.
```
  scenario "User edits a created post" do
    log_in_test_user
    time_of_post = Time.local(2019, 9, 1, 12, 0, 0)
    Timecop.freeze(time_of_post)
    submit_post("I'm prime for editing - post 1")
    Timecop.return
    new_time = Time.local(2019, 9, 1, 12, 15, 0)
    Timecop.freeze(new_time)
    expect(page).not_to have_link 'Edit Post'
    Timecop.return
  end
```

