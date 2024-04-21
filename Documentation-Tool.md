# Documentation Tool: phpDocumentor

## Installation Process:
Followed the steps shown in the YouTube Video below (Link Given): 
[Youtube_link](https://youtu.be/4121K5bI2C0?si=WCIqxs15Y79sIAAT)

## Source Code Documentation Example:
`   
  
<php   
  
class TestClass{  

      private $names;
      private $actions;

      /**
       * TestClass constructor.
       * @param $names
       * @param $actions
      */
      public function __construct($names, $actions){
            $this -> names = $names;
            $this -> actions = $actions;
      }


      /**
       * @param $prefix
       * @return string
      */
      public function getName($prefix){
             return $prefix.$this -> name[0];
      }
}  
`
