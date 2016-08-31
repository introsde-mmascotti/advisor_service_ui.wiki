# Advisor Service UI
This service aggregates the functionalities of the [Healthprofile Storage Service](https://github.com/introsde-mmascotti/healthprofile_storage_service), 
the [Recipe Service](https://github.com/introsde-mmascotti/recipe_service)
and the [Advisor Service](https://github.com/introsde-mmascotti/advisor_service) in a single webservice 
in order that they can be consumed by an user agent without calling different webservices.  

## WSDL location
``` https://isdemm-advisorui.herokuapp.com?wsdl ```   

##Objects
For the description of the objects used by this webservice see their description in the webservice where they are defined:
* [Person](https://github.com/introsde-mmascotti/healthprofile_storage_service/wiki#person)
* [Measure](https://github.com/introsde-mmascotti/healthprofile_storage_service/wiki#measure)
* [Recipe](https://github.com/introsde-mmascotti/recipe_storage_service/wiki#recipe)
* [Ingredient](https://github.com/introsde-mmascotti/recipe_storage_service/wiki#ingredient)

##Methods

###Person and healthprofile
```Person getPerson(Integer person_id)```  
Retrieves the person identified by *person_id*.  

```List<Measure> getHealthprofile(Integer person_id)```  
Retrieves the healthprofile of the person identified by *person_id*.  

```Measure getMeasure(Integer person_id, String type)```  
Retrieves the measure of the specified *type* of the person identified by *person_id*.  

```List<Measure> getMeasureHistory(Integer person_id, String type, Calendar from, Calendar to)```  
Retrieves the measure history of the measure *type* of the person identified by *person_id*.  The period of time is limited by the parameters *from* and *to*.

```Person savePerson(Person p) ```  
Creates or updates the person *p* in the database.  

```void saveHealthprofile(int person_id, List<Measure> measures)```  
Saves all *measures* as healthprofile for the person identified by *person_id*.  

```void saveMeasure(int person_id, Measure measure, boolean update)```  
Saves the *measure* for the person identified by *person_id*. The *update* flag indicates whether the existing measure should be replaced/archived.  

###Recipes

```List<Recipe> findRecipe(String search_item, String author)```  
Returns a list of all recipes of the specified *author* containing *search_item* in their name. If the author is 'null' the recipes of all authors are considered.

```List<Ingredient> findIngredient(String search_term)```  
Returns a list of ingredients matching the *search_term* in their name.  

```Recipe saveRecipe(Recipe r)```  
Saves or updates the specified recipe *r* and returns it.  

```Recipe addRecipeIngredient(Recipe r, Ingredient ingr, double amount)```  
Adds the ingredient *ingr* to the recipe *r* as stated in the *amount* parameter.  

```Recipe removeRecipeIngredient( Recipe r, Ingredient ingr)```  
Removes the ingredient *ingr* from the recipe *r*.  

```Recipe replaceRecipeIngredient(Recipe r, Ingredient ingr, double amount)```  
Adapts the amount of the ingredient *ingr* in the recipe *r* as stated in the *amount* parameter.  

###Health advice
```String getHealthAdvice(Person p, List<Recipe> recipes)```  
Returns a health advice about fitness, weight and meals for the person *p* and the *recipes* he/she wants to consume.