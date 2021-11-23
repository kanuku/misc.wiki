
# Variables


### Lesson 1 - Primitive types
```golang
// You can edit this code!
// Click here and start typing.
package main

import "fmt"

func main() {

	var i int
	i = 42
	fmt.Println(i)

	var f float32 = 3.14
	fmt.Println(f)

	firstName := "Fernando"
	fmt.Println(firstName)

	b := true
	fmt.Println(b)

	c := complex(3, 4)
	fmt.Println(c)

	r, im := real(c), imag(c)
	fmt.Println(r, im)
}

```


### Lesson 2 - Point references
```golang
// You can edit this code!
// Click here and start typing.
package main

import "fmt"

func main() {

	// -- pointer operator
	var firstName *string = new(string)

	// -- deferentiator operator
	*firstName = "Fernando"

	fmt.Println(*firstName)
	fmt.Println(*firstName)

	// -- address operator
	lastName := "Benjamin"
	fmt.Println(lastName)

	// -- create a point to the address of the variable
	ptr := &lastName
	fmt.Println(ptr, *ptr)

	// -- we are changing by value
	lastName = "Tricia"
	fmt.Println(ptr, *ptr)

}




```
