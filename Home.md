






using System;
using System.Collections;
using System.Collections.Generic;

namespace ConsoleApp1
{
    class Program
    {
        public static string charXInt(string s, int n)
        {
            string sr = "";
            for(int i = 0; i < n; i++)
            {
                sr = sr + s;
            }
            return sr;
        }
        public static string convertToString(int number,int count)
        {
            string c1 ="";
            string c2 = "";
            string c3 = "";
            
            if(count == 1)
            {
                c1 = "I";
                c2 = "V";
                c3 = "X";
            }
            if (count == 10)
            {
                c1 = "X";
                c2 = "L";
                c3 = "C";
            }
            if(count ==100)
            {
                c1 = "C";
                c2 = "D";
                c3 = "M";
            }
            if(count == 1000)
            {
                c1 = "M";
            }
            string result="";
            int n = number * count;
            if(n*count == count)
            {
                result= c1;
            }
            if( 5 * count == number * count)
            {
                result= c2;
            }
            if (n <= 3 *count)
            {
                result= charXInt(c1, number);
            }
            if(n == 4 * count)
            {
                result = c1 + c2;
            }
            if(n > 5*count && n<=8*count)
            {
                string chars = charXInt(c1, number);
                result = c2 + chars;
            }
            if(n == 9 *count)
            {
                result = c1 + c3;
            }
            return result;
        }
        public static string Reverse(Stack<string> s)
        {
            string result = "";
            while(s.Count > 0)
            {
                string letter = s.Pop();
                result = result + letter;            
            }
            return result;
        }
        public static void RomNumeric(int n)
        {
            //List<string> letters = new List<string>() ;
            Stack<string> letters = new Stack<string>();
            string letters2 = "";
            int count = 1; 
            while (n >= 1)
            {
                int number = n % 10;
                n = n / 10;
                string s= convertToString(number, count);
                letters.Push(s);
                letters2 = letters2 + s;
                count = count * 10;                
            }
            string reverse = Reverse(letters);
            Console.WriteLine(reverse);

        }
        static void Main(string[] args)
        {
            RomNumeric(2014);
            RomNumeric(1954);
            RomNumeric(1990);
        }
    }
}
