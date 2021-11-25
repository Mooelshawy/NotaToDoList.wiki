**# Firstly, what is Room and why Room?**
 > Room is an abstraction layer over SQlite database to allow fluent database access..
>  Traditionally, using database in your android app require lot of efforts in writing error prone boiler plate code, but with room, you can get 
>  your database up and running with just few lines of code.Room provides you with the following benefits

***

Unlike Sqlite, they require less time and effort to create
Errors are checked at compile time, this makes it possible to avoid unexpected crashes

# # Adding the needed dependencies
> First, we need to add the needed dependencies that will enable us to use the Room library.
> We can do so with some simple lines in the build.gradle (Module:app) file

`dependencies {`
    `implementation "androidx.room:room-runtime:$room_version"`
    `implementation "androidx.legacy:legacy-support-v4:1.0.0"`
    `implementation 'androidx.lifecycle:lifecycle-extensions:2.0.0'`
    `implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.0.0'`
    `kapt "androidx.room:room-compiler:$room_version"`
`}`


# We also need to create a variable for the room version in our build.gradle (Project) file
`buildscript {`
  `ext.room_version = '2.1.0-alpha01'`
`}`

***
Android Room using Kotlin

#Room is a part of the Android Architecture components which provides an abstraction layer over SQlite
 which allows for a more robust database access while still providing the full power of SQlite.

 ###  Room Basics  ###
###  The Room library consists of 3 major components
           ##  /// Entity Dao  DataBase ///
 1-**Entity**
 > The Entity represents a table with in the database and has to be annotated with # @Entity #
>  Each Entity consist of a minimum of one field has to define a  **primary key** 

 2-**DAO (Database Access Object):**
 > In Room you use data access objects to access and manage your data.
>  The DAO is the main component of Room and includes methods that offer access to your apps
>  database it has to be annotated with ### @Dao ###. DAOs are used instead of query builders
>  and let you separated different components of your database e.g. current data and statistics,
>  which allows you to easily test your database.

 3-**Database**:
  > Serves as the database holder an is the main access point to your relational database.
>   It has to be annotated with ### @Database ### and extends the # RoomDatabase #.
>   It also contains and returns the Dao (Database Access Object).

***

# Resources
> 1. **ViewModel**
> 1. **LiveData**
> 1. **Room**
> 1. **Data Binding**
> 1. **Navigation Component**
> 1. **Kotlin Coroutines**
> 1. **RecyclerView Animators**

***
