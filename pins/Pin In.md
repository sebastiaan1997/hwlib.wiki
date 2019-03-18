# Pin in

OO Representation of a GPIO pin that is set to read mode.

## Properties

There are no properties

## Methods

### bool read()
The read method reads the given pin.
#### Example 
```cpp
int main(){
    hwlib::target::pin_in current_pin(hwlib::target::pins::d1);
    if(current_pin.read()){
        // Will be executed if a pin if high
        hwlib::cout << "High" << hwlib::endl;
    }
    else {
        // Will be exectued if a pin is low
        hwlib::cout << "Low" << hwlib::endl;
    }
}
```
### void refresh()
If a pin is buffered, in case if it is on a I/O extender you can get the latest value of the pin by calling refresh()
#### Example 
In the example case, there is a button connected to pin d1 on a Arduino due.
First the button is unpressed. It will be readed. The output will be ```false```. Then the button is pressed, is will readed again and still will be ```false```. Then refresh is called, the pin will return ```true```

```cpp
int main(){
    // Instanciate a pin at D1
    hwlib::target::pin_in current_pin(hwlib::target::pins::d1);
    // Enable boolalhpa (converts booleans to true and false)
    hwlib::cout << hwlib::boolalhpa;
    // Read without pressed
    hwlib::cout << current_pin.read() << hwlib::endl; // false
    // Press the button
    hwlib::cout << current_pin.read() << hwlib::endl; // false
    // Refresh the pin.
    current_pin.refresh();
    hwlib::cout << current_pin.read() << hwlib::endl;// true
    //Unpress the button
    hwlib::cout << current_pin.read() << hwlib::endl;// true
    // Refresh again
    current_pin.refresh();
    // The buffered value will be false
    hwlib::cout << current_pin.read() << hwlib::endl;// false
}

```

## Definition

```cpp
namespace hwlib{
    /// input pin interface
    /// 
    /// This class abstracts the interface for an input-only pin.
    class pin_in {
    public:
    /// @copydoc pin_in_out::read()
    virtual bool read() = 0;
    
    /// @copydoc pin_in_out::refresh()  
    virtual void refresh(){ }

    };
}
```