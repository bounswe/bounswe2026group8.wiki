# Sequence Diagram 1
# Sequence Diagram 2
# Sequence Diagram 3
```mermaid
sequenceDiagram
    title SD3: User Creates a Forum Post

    actor E as User
    participant FP as Forum Page
    participant FS as ForumService
    participant Post as ForumPost
    participant DB as Database

    E->>FP: clickCreatePost()
    FP->>FP: displayPostForm()
    FP-->>E: showPostForm(title, content, tags)

    E->>FP: fillPostForm(title, content, tags)
    E->>FP: submitPost()

    FP->>FS: createPost(author, title, content, tags)
    FS->>FS: validatePostContent()

    alt content is valid
        FS->>Post: new ForumPost(author, title, content, isExpertPost=false)
        Post->>DB: save()
        DB-->>Post: postId
        Post-->>FS: post
        FS-->>FP: postCreatedSuccess(post)
        FP-->>E: displaySuccessMessage()
        FP->>FP: navigateToPost(postId)
        FP-->>E: showPost(post)
    else content is invalid
        FS-->>FP: validationError(errorMessage)
        FP-->>E: displayErrorMessage(errorMessage)
    end
```
# Sequence Diagram 4
```mermaid
sequenceDiagram
    title SD4: User Searches, Filters and Interacts with a Forum Post

    actor U as User (Ali)
    participant FP as Forum Page
    participant FSS as ForumSearchService
    participant Post as ForumPost
    participant V as Vote
    participant DB as Database


    Note over U, DB: Search in Forum
    U->>FP: clickForumSection()
    FP->>FSS: browseAll()
    FSS->>DB: fetchAllPosts()
    DB-->>FSS: posts
    FSS-->>FP: postList
    FP-->>U: displayForumPosts(postList)

    U->>FP: typeSearchQuery("earthquake")
    FP->>FSS: search("earthquake")
    FSS->>DB: queryPostsByKeyword("earthquake")
    DB-->>FSS: filteredPosts
    FSS-->>FP: searchResults
    FP-->>U: displaySearchResults(searchResults)
    

    Note over U, DB: Filter by Poster Type
    U->>FP: selectFilter("professionals")
    FP->>FSS: filterByPosterType(EXPERT)
    FSS->>DB: queryPostsByPosterType(EXPERT)
    DB-->>FSS: expertPosts
    FSS-->>FP: filteredResults
    FP-->>U: displayFilteredResults(filteredResults)


    Note over U, DB: Browse and Open Post
    U->>FP: selectPost("Emergency Kit Preparation")
    FP->>FSS: getPostDetails(postId)
    FSS->>DB: fetchPost(postId)
    DB-->>FSS: post
    FSS-->>FP: postDetails
    FP-->>U: displayPostDetails(title, content, author, voteCount)


    Note over U, DB: Upvote Post
    U->>FP: clickUpvote(postId)
    FP->>Post: addVote(userId, UPVOTE)
    Post->>V: new Vote(userId, postId, UPVOTE)
    V->>DB: save()
    DB-->>V: voteId
    V-->>Post: vote
    Post->>Post: updateVoteCount()
    Post->>DB: save()
    Post-->>FP: updatedVoteCount
    FP-->>U: displayUpdatedVoteCount(voteCount)

    Note over U, DB: Read Comments
    U->>FP: scrollToComments()
    FP->>Post: getComments(postId)
    Post->>DB: fetchComments(postId)
    DB-->>Post: comments
    Post-->>FP: commentList
    FP-->>U: displayComments(commentList)
```

# Sequence Diagram 5 — Priority Notification & View Emergency Report

```mermaid
sequenceDiagram
    title Use Case 5: Receive and View Emergency Request

    actor User as Medical Expert (Dr. Emre)
    participant Notification as Notification Service
    participant App as Mobile App
    participant Backend as Backend Server
    participant Map as Map Service

    Notification ->> App: Push emergency notification
    App ->> User: Display priority notification

    User ->> App: Tap notification
    App ->> Backend: Request emergency report

    Backend -->> App: Emergency details (description, urgency, location)

    App ->> Map: Request map data
    Map -->> App: Map with emergency location

    App ->> User: Display Emergency Report Page
```
# Sequence Diagram 6 - Respond to Emergency Request
```mermaid
sequenceDiagram
title Use Case 6: Respond to Emergency Request

actor User as Medical Expert (Dr. Emre)
participant App as Mobile App
participant Backend as Backend Server
participant DB as Database

User->>App: View Emergency Report Page

User->>App: Scroll to comment section
User->>App: Write comment "I am on my way to help"
User->>App: Submit comment

App->>Backend: Send comment(requestID, text)

Backend->>DB: Store comment
DB-->>Backend: Success

Backend->>Backend: Update request status "Medical Expert Responding"

Backend-->>App: Confirmation

App-->>User: Display status tag "Medical Expert Responding"
```

# Sequence Diagram 7
# Sequence Diagram 8