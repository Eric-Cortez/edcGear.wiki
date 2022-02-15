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
```
## When the user navigates to the (Product List page)
```
session = {
    user: { id: 1, username: 'J-Smith', firstName: "John", lastName: "Smith", email: 'john@user.io', createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z' }
}
productsList = {
    products: {
        "productId1": {
            productId: 1,
            userId: 1,
            categoryId: 1,
            name: "product-name",
            imageUrl: "image-url.png",
            price: 30.99,
            description: "Game description goes here"
        },
        "productId2": {
            productId: 2,
            userId: 1,
            categoryId: 1,
            name: "product-name",
            imageUrl: "image-url.png",
            price: 30.99,
            description: "Game description goes here"
        },
        "productId3": {
            productId: 2,
            userId: 1,
            categoryId: 1,
            name: "product-name",
            imageUrl: "image-url.png",
            price: 30.99,
            description: "Game description goes here"
        },
        productsList: [{...}, {...}, {...}] //["product1", "product2", ect.]
    },
```

## When the user navigates to the (Shopping Chart)

```
shoppingCarts = {
    shoppingCart: {
        id: 1,
        userId: 2,
        cartItemsId: {
            "cartItemsId1": { id: 1, productId: 2, quantity: 2},
            "cartItemsId2": { id: 2, productId: 3, quantity: 2},
            "cartItemsId3": { id: 3, productId: 8, quantity: 2},
            cartItemsList: [{...}, {...}, {...}]
        }
    },
```
## When the user navigates to the (Product Detail page w/ Comments/Reviews)
```
productDetailPage = {
    product: {
        "productID1": { productId: 1, userId: 1, categoryId: 1, name: "product-name", imageUrl: "image-url.png", price: 30.99, description: "Game description goes here"},
        productsList: []
    },
    reviews: {
        "reviewID1": { id: 1, userId: 4, productId: 1, title: "title", content: "content goes here", createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z'},
        "reviewID2": { id: 2, userId: 3, productId: 1, title: "title", content: "content goes here", createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z' },
        "reviewID3": { id: 3, userId: 2, productId: 1, title: "title", content: "content goes here", createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z' },
        "reviewID4": { id: 4, userId: 1, productId: 1, title: "title", content: "content goes here", createdAt: '2022-01-14T01:58:29.457Z', updatedAt: '2022-01-14T01:58:29.457Z' },
        reviewsList: [{ ...}, { ...}, { ...}]
    },
```