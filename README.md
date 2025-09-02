# -program-to-input-marks-of-3-subjects-and-print-the-average.


  #include <stdio.h>

int main()
{
  float maths,english,science,average;
  printf("enter maths marks\n");
  scanf("%f",&maths);
  
  printf("enter english marks\n");
  scanf("%f" , &english);
  
  printf("enter science marks\n");
  scanf("%f" ,&science);
  
  average=(maths+english+science)/3;
  
  printf("average marks %f",average);

    
}
