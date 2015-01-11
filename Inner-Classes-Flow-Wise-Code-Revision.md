Java Inner Class:

It is a class inside another class. To force a data model to follow a hierarchical relationship  

Member Class:

In java we can hide data using private fields. But we can also create member classes which can by ultimate source of encapsulation as it is only visible to the class it is contained in.

Look at the following base classes. We will modify it going further.

############# JarOfOlives.java ################  


           package com.shahbaz.learning.innerclass.memberclasses;
           import java.util.ArrayList;
           public class JarOfOlives {

	         public ArrayList<Olive> jarOfOlives;

	               /*
	                 * Initializer block. Created on object construction only. Basically it is
	                 * called by the constructor after the super() has been called (Either
	                 * explicitly or implicitly). Has access to all member variables unlike
	                 * static blocks
	                  */
	                   {
		                System.out.println("Initializing . . . ");
		                jarOfOlives = new ArrayList<Olive>();
		                jarOfOlives.add(new Olive("American", "Golder"));
	                    }
	           public JarOfOlives(int numberOfOlives, String oliveName, String oliveColor) {
		       for (int i = 0; i < numberOfOlives; i++) {
			jarOfOlives.add(new Olive(oliveName, oliveColor));
		                  }
	                    }
                       }



############ Olive.java ##############



             package com.shahbaz.learning.innerclass.memberclasses;
              public class Olive {
	                      private String oliveName;
	                      private String oliveColor;

	                      public Olive(String oliveName, String oliveColor) {
		                                   this.oliveColor = oliveColor;
		                                   this.oliveName = oliveName;
	                                         }
	                      public String getOliveName() {
		                          return oliveName;
	                                  }

	                      public void setOliveName(String oliveName) {
		                          this.oliveName = oliveName;
	                                  }
	                      public String getOliveColor() {
		                           return oliveColor;
	                                  }
	                      public void setOliveColor(String oliveColor) {
		                            this.oliveColor = oliveColor;
	                                  }
	                      @Override
	                      public String toString() {
		              return "Olive [oliveName=" + oliveName + ", oliveColor=" + oliveColor+ "]";
	                                   }
                                  }



############### Demo.java ##################



                   package com.shahbaz.learning.innerclass.memberclasses;
                   public class MemberClass {
	                    public static void main(String[] args) {
		                 JarOfOlives jarOfOlives = new JarOfOlives(3, "European", "Green");

		                  for (Olive olive : jarOfOlives.jarOfOlives) {
			                    System.out.println(olive);
		                                    }
	                                     }
                                       }



Notice that entire application can view the implementation of Olive class and use it. We will now change it such that only JarOfOlives class can use it. Any other part of application will have to go through the JarOfOlives to use the Olive Class.

To do this we will make Olive Class as member of class JarOfOlives

############# JarOfOlives.java ################


               
               package com.shahbaz.learning.innerclass.memberclasses;
               import java.util.ArrayList;
               public class JarOfOlives {
	                    public ArrayList<Olive> jarOfOlives;

	                            /*
	                             * Initializer block. Created on object construction only. Basically it is
	                             * called by the constructor after the super() has been called (Either
	                             * explicitly or implicitly). Has access to all member variables unlike
	                             * static blocks
	                             */
	                               {
		                          System.out.println("Initializing . . . ");
		                          jarOfOlives = new ArrayList<Olive>();
		                          jarOfOlives.add(new Olive("American", "Golden"));
	                               }

	                               public void addOlives(String oliveName, String oliveColor) {
		                                 jarOfOlives.add(new Olive(oliveName, oliveColor));
	                                        }

	                               public void displayOlives() {
		                              for (Olive olive : jarOfOlives) {
			                      System.out.println(olive.oliveName + " --- " +olive.oliveColor);
		                                             }
	                                         }
	                          /**
	                           * The Olive member class iS unknown to the outer world now. Totally
	                           * encapsulated and can be used by JarOfOlives only.
	                           * 
	                           *	
	                           */
	                            class Olive {
		                                 private String oliveName;
		                                 private String oliveColor;

		                                 public Olive(String oliveName, String oliveColor) {
			                                        this.oliveColor = oliveColor;
			                                        this.oliveName = oliveName;
		                                                }

		                                 public String getOliveName() {
			                                        return oliveName;
		                                                }

		                                 public void setOliveName(String oliveName) {
			                                        this.oliveName = oliveName;
		                                                }

		                                 public String getOliveColor() {
			                                          return oliveColor;
		                                                }

		                                 public void setOliveColor(String oliveColor) {
			                                            this.oliveColor = oliveColor;
		                                                 }
		                                 @Override
		                                 public String toString() {
			                              return "Olive [oliveName=" + oliveName + ", oliveColor="
					                       + oliveColor + "]";
		                                                 }
	                                      }

################# Demo.java ###################


              package com.shahbaz.learning.innerclass.memberclasses;
              public class MemberClass {
	        public static void main(String[] args) {
		            JarOfOlives jarOfOlives = new JarOfOlives(3, "European", "Green");

		                   for (Olive olive : jarOfOlives.jarOfOlives) {
			                            System.out.println(olive);
		                                            }
	                                             }
                                         }



We have totally removed the Olive class right now and moved it inside a JarOfOlives totally encapsulated from outer world. 

Local Inner Class:

We will drill further into the rabbit hole of encapsulation. Local Inner class is defined within a code block and only visible within the code block.

For demonstration we will use the JarOfOlives which after previous refactoring got Olive class as its member variable. We will make a small rule for our application like before displayOlives () we have to open the lid of the jar.

Since the action OpenLidOfJar will only be called when we do a displayOlives () we will encapsulate it so that it is used only by that method. So technically we will make a local class just like local variable inside a method.



############### JarOfOlives.java ##############


            package com.shahbaz.learning.innerclass.memberclasses;
            import java.util.ArrayList;
            public class JarOfOlives {
	            public ArrayList<Olive> jarOfOlives;

	             /*-------------------------------------------------------------------------
	              * Initializer block. Created on object construction only. Basically it is
	              * called by the constructor after the super() has been called (Either
	              * explicitly or implicitly). Has access to all member variables unlike
	              * static blocks
	              *--------------------------------------------------------------------------*/
	                  {
		             System.out.println("Initializing . . . ");
		             jarOfOlives = new ArrayList<Olive>();
		             jarOfOlives.add(new Olive("American", "Golden"));
	                  }

	                  public void addOlives(String oliveName, String oliveColor) {
		                          jarOfOlives.add(new Olive(oliveName, oliveColor));
	                                 }

	                  public void displayOlives() {

		             /*--------------------------------------------------------------------------
		              * To dispayOlives we will have to open the jar. But we do no want  outer world
		              * to know how to open it as they are only bothered about displaying olives.
		              * 
		              * But we have to  open the jar to display it anyways !!!
		              * 
		              * So, we make a local inner class just like local variable.This 
                              * class by default is private as it cannot be used outside.		 
		              *--------------------------------------------------------------------------*/

		              class OpenLidOfJar {
			               public void open() {
				           System.out.println("Opening the jar");
			                                  }
		                                }
		            /*
		             * Immediately calling the open method
		             */
		                new OpenLidOfJar().open();
		
		                   for (Olive olive : jarOfOlives) {
			             System.out.println(olive.oliveName + " ---   " + olive.oliveColor);
		                                            }
	                                            }

	                 /**
	                  * The Olive member class iS unknown to the outer world now. Totally
	                  * encapsulated and can be used by JarOfOlives only.  
	                  */
	                       class Olive {
		                   private String oliveName;
		                   private String oliveColor;

		                   public Olive(String oliveName, String oliveColor) {
			                                this.oliveColor = oliveColor;
			                                this.oliveName = oliveName;
		                                          }

		                   public String getOliveName() {
			                      return oliveName;
		                              }

		                   public void setOliveName(String oliveName) {
			                       this.oliveName = oliveName;
		                              }
		                   public String getOliveColor() {
			                       return oliveColor;
		                              }

		                   public void setOliveColor(String oliveColor) {
			                        this.oliveColor = oliveColor;
		                              }

		                   @Override
		                   public String toString() {
			                return "Olive [oliveName=" + oliveName + ", oliveColor="
					               + oliveColor + "]";
		                                             }
	                               }
                              }


Notice we have done no changes in the Demo.java class as it does not need know how to open a jar. It is only bothered about displaying the contents. 

Anonymous Class:

It is almost the same as Local Inner classes but without a name. It can be done by extending a class or implementing an interface. 

################# JarOfOlives.jar ###############

            package com.shahbaz.learning.innerclass.memberclasses;
            import java.util.ArrayList;
            public class JarOfOlives {
	           public ArrayList<Olive> jarOfOlives;	
	           public static final String STORED_PASSWORD ="password";

	          /*-------------------------------------------------------------------------
	           * Initializer block. Created on object construction only. Basically it is
	           * called by the constructor after the super() has been called (Either
	           * explicitly or implicitly). Has access to all member variables unlike
	           * static blocks
	           *--------------------------------------------------------------------------*/
	                  {
		             System.out.println("Initializing . . . ");
		             jarOfOlives = new ArrayList<Olive>();
		             jarOfOlives.add(new Olive("American", "Golden"));
	                  }

	           public void addOlives(String oliveName, String oliveColor) {
		                jarOfOlives.add(new Olive(oliveName, oliveColor));
	                        }

	         public void displayOlives() {
		
		/*--------------------------------------------------------------------------
		 * To dispayOlives we will have to open the jar. But we do no want  outer world
		 * to know how to open it as they are only bothered about displaying olives.		 
		 * But we have to  open the jar to display it anyways !!!
		 *
		 * This can be done by inner class but here is a more elegant way.
		 * 
		 * There are lot of things that  need to opened so we can have an interface/abstract
                 *class/parent class saying open(). And we can implement/override based on our  needs.
		 *	  
		 *--------------------------------------------------------------------------*/
	
		  new OpenAnything() {			
			      @Override
			      public void open() {
				     System.out.println("Opening the jar");				
			                          }
		                      }.open();;
		
		                      for (Olive olive : jarOfOlives) {
			              System.out.println(olive.oliveName + " ---   " + olive.oliveColor);
		                                                       }
	                              }

	/**
	 * The Olive member class iS unknown to the outer world now. Totally
	 * encapsulated and can be used by JarOfOlives only.	 
	 */
	class Olive {
		private String oliveName;
		private String oliveColor;

		public Olive(String oliveName, String oliveColor) {
			this.oliveColor = oliveColor;
			this.oliveName = oliveName;
		}

		public String getOliveName() {
			return oliveName;
		}

		public void setOliveName(String oliveName) {
			this.oliveName = oliveName;
		}

		public String getOliveColor() {
			return oliveColor;
		}

		public void setOliveColor(String oliveColor) {
			this.oliveColor = oliveColor;
		}

		@Override
		public String toString() {
			return "Olive [oliveName=" + oliveName + ", oliveColor="
					+ oliveColor + "]";
		                          }
	                             }
                     }



########################################################################









