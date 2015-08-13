Class Overview
==============

Role Mixins
-----------

* **ValueObject** include Adamantium, Equalizer(all attrs), and Lift
* **Entity** include Lift, Equalizer(id attr[s])

Shells
------

* **PortfoliosController** Load Portfolio from PortfolioStore; use FetchDataWorker to load missing data
* **FetchDataWorker** Fetch data for a GitHub user using GithubAPI, and store results in a PortfolioStore

Adapters
--------

* **PortfolioStore** Persist and load Portfolio objects in the Rails cache
* **GithubApi** Fetch data from the GitHub API, returning data structured in Value objects

Entities
--------

* **Repo** (GitHub Repository) A value object that allows mutability for convenience (in practice, it is not modified after being built)
* **Header** An ActiveRecord model that stores a user's customized copy for the user's portfolio header

Value Objects
-------------

* **Portfolio** A presenter with convenience methods for views to access all the data needed to render a portfolio; it composes all the other value objects and can be serialized/deserialized
* **ResponseObjectConverter** Factory that creates value objects from API data
* **Comment** Comment data
* **Commit** Commit data, with methods to derive short sha and parts of the commit message
* **Issue** Issue/PR data, with convenience methods for state and user lifecycle roles
* **RepoRelevance** Determine how relevant a repository is based on several RelevanceFactors
* **RelevanceFactor** Holds a value (score) and weight for a particular category
* **Stats** Given raw numbers from an API response, derive statistics of interest
* **User** A GitHub user's name and login
* **UserRole** Given stats for a user, calculate the user's contribution role
* **Version** A versioned release; calculates its age

Other
-----

* **Branding** Derive colors from a hue; look up the hue in application config if not given
