# Slices of State

```
const rootReducer = combineReducers({
    session: sessionReducer,
    posts: postsReducer,
    comments: commentsReducer,
    users: usersReducer,
    search: searchReducer,
    likes: likesReducer,
    followers: followersReducer, 
});

## Session 
```
session = {
    user: { id: 1, username: 'J-Smith', firstName: "John", lastName: "Smith", email: 'john@user.io', createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z' }
}
``` 

## users 

```
users = {
    users: {
      1: {
        id: 1,
        username: test1,
        email: test1@test.com
        imageUrl: "test.png",
      },
      2: {
        id: 2,
        username: test2,
        email: test2@test.com
        imageUrl: "test.png",
      },

    },,
        usersList: [{...}, {...}, {...}] //["user1", "user2", ect.]
    },
```


## Posts
```
posts = {
    posts: {
      1: {
        id: 1,
        userId: 10,
        imageUrl: "test.png",
        body: "content here",
        createdAt: Feb 08 06:59:32,
        updatedAt: Feb 08 06:59:32
      },
      2: {
        id: 2,
        userId: 5,
        imageUrl: "test.png",
        body: "content here",
        createdAt: Feb 08 06:59:32,
        updatedAt: Feb 08 06:59:32
       }
    },,
        postList: [{...}, {...}, {...}] //["post1", "post2", ect.]
    }
```

## Comments 

```
comments = {
    comments: {
      1: {
        id: 1,
        userId: 10,
        postId: 1,
        body: "content here",
        createdAt: Feb 08 06:59:32,
        updatedAt: Feb 08 06:59:32
      },
      2: {
        id: 2,
        userId: 5,
        postId: 2,
        body: "content here",
        createdAt: Feb 08 06:59:32,
        updatedAt: Feb 08 06:59:32
       }
    },,
        commentList: [{...}, {...}, {...}] //["comment1", "comment2", ect.]
    }
```

## Likes 

```
likes = {
    likes: {
      1: {
        id: 1,
        userId: 10,
        postId: 1,
      },
      2: {
        id: 2,
        userId: 5,
        postId: 2,
       }
    },,
        likeList: [{...}, {...}, {...}] //["like1", "like2", ect.]
    }
```

## Followers 

```
followers = {
    followers: {
      1: {
        id: 1,
        userId: 5,
        followerId: 1,
      },
      2: {
        id: 2,
        userId: 5,
        followerId: 2,
       }
    },,
         followerList: [{...}, {...}, {...}] //["follower1", "follower2", ect.]
    }
```


