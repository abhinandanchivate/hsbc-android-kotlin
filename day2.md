data class User(val name: String, val email: String?)
fun display(user: User?) {
    val mail = user?.email?.lowercase()?.let { "<$it>" } ?: "<no-email>"
    println("${user?.name ?: "Guest"} $mail")
}

fun main(){
    val u1 = User("Abhi", "ABHI@MAIL.COM")
    val u2 = User("Advik", null)
    val u3: User? = null
    display(u1)
    display(u2)
    display(u3)
}

/*
 * data class : it is a sp class in kotlin to hold the data (DTO)
 * tostring equals hashcode copy 
 * User : name of the class
 * val : immutable : (all fields are immutable)
 *  email:string ? : it will hold string or null
 * 
 * fun : to delcare the function.
 * display : name of the function
 * user:User? : user : ref , User? : type / class ? : makes it nullable we can pass the null here
 * display ==> may acceept null 
 * 
 * val mail = user?.email?.lowercase()?.let { "<$it>" } ?: "<no-email>"
 * 
 * val => 
 * mail => Result
 * user?. ===> ?.safe-call operator.
 * if user == null ===> null ==> skip
 * user!=null ==> it will access the eamil
 * .lowercase() => function
 * ?. ==> 
 * let{} : scoped function. ==> block of code 
 * 
 * it : implicit name fo the current value  
 * 
 * */
