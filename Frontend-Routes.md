## Component Tree
* `Root`
  * `App`
    * `NavBar`
    * /Main Components/
    * `Footer`

## Main Components
* `/`
  * `HomeWelcome`
  * `WebPlayerLaunchButton`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId/`
  * `ProfileWelcome`
  * `AccountOverviewComponent`
  * `Account Overview`

* `/WebLauncherHome/featured`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `WeblauncherMainfeatured`
    * `SongPlayer`

* `/WebLauncherHome/charts`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `WeblauncherMaincharts`
    * `SongPlayerFooter`

* `/WebLauncherHome/Podcasts`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `WeblauncherMainpodcasts`
    * `SongPlayerFooter`

* `/WebLauncherHome/createPlaylist`
  * `CreatePlaylistComponent`

* `/WebLauncherHome/search`
  * `SearchComponent`


* `/WebLauncherHome/search/:searchedWord`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `TopResultComponent`
    * `SongPlayerFooter`


* `/WebLauncherHome/search/:searchedWord/artists`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `ResultArtistsComponent`
    * `SongPlayerFooter`


* `/WebLauncherHome/search/:searchedWord/songs`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `ResultSongsComponent`
    * `SongPlayerFooter`

* `/WebLauncherHome/search/:searchedWord/albums`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `ResultAlbumsComponent`
    * `SongPlayerFooter`




* `/WebLauncherHome/search/artist/:artistId`
  * `WebLauncherComponent`
    * `WebPlayerSidebar`
    * `ArtistWelcomeComponent`
    * `SongPlayerFooter`




