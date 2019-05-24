using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using LinQProj.Model;

namespace LinQProj
{
    class Program
    {
        public static void Main(string[] args)
        {
            // LinqSelect();
            //LinqWhere();
            //LinqUpperLower();
            LinqMultiplejoins();
            //LinqOrderBy();


//            using (employeeEntities context = new employeeEntities())
//            {
//                // Insert Data into Table

            //                student std1 = new student
            //                {
            //                    roll = 3,
            //                    name = "Stephen"
            //                };
            //                context.students.Add(std1);
            //                context.SaveChanges();

            //                // Read First row data

            //                student std2 = context.students.Where(a=>a.name=="Sam").FirstOrDefault(x => x.roll == 1);
            //                var std3 = (from var1 in context.students
            //                    where var1.roll.Equals(1)
            //                    select var1).FirstOrDefault();
            ////Console.WriteLine(std.name);
            ////Console.ReadLine();

            //// Read all data
            ////     foreach (var stud in context.students)
            ////    {
            ////        Console.WriteLine(stud.name);
            ////    }

            ////Console.ReadLine();

            //// Update single row Data 

            //student std = context.students.FirstOrDefault(x => x.roll == 1);
            //                std.name = "UpdateSam";
            //                context.SaveChanges();

            //                // Update 


            //                //var stud = from data in context.students
            //                //    orderby data.name
            //                //    select data;
            //                //foreach (student studdetails in stud)
            //                //{
            //                //    if (studdetails.roll == 1)
            //                //    {
            //                //        studdetails.name = "Updated Employee One";
            //                //    }
            //                //}
            //                //context.SaveChanges();

            //                //delete Data

            //                //student std = context.students.FirstOrDefault(x => x.roll == 1);
            //                //context.students.Remove(std);
            //                //context.SaveChanges();

            //                //from t1 in db.Table1
            //                //    join t2 in db.Table2 on t1.field equals t2.field
            //                //    select new { t1.field2, t2.field3 }


            //            }
        }

        public static void LinqSelect()
        {
            using (employeeEntities context = new employeeEntities())
            {
                var stud = from s in context.students
                           select s;
                foreach (var i in stud)
                {
                    Console.WriteLine(i.name);
                    
                }
                Console.ReadLine();
            }
        }

        public static void LinqWhere()
        {
            using (employeeEntities context = new employeeEntities())
            {
                var stud = from s in context.students
                    where s.roll==1
                    select s;
                foreach (var i in stud)
                {
                    Console.WriteLine(i.name);

                }
                Console.ReadLine();
            }
        }

        public static void LinqUpperLower()
        {
            using (employeeEntities context = new employeeEntities())
            {
                List<student> studlist = context.students.ToList();
                var student = from s in studlist
                    //where s.roll == 1
                    select new {Upper=s.name.ToUpper(),Lower=s.name.ToLower() };
                foreach (var i in student)
                {
                    Console.WriteLine( i.Upper,i.Lower);

                }
                Console.ReadLine();
            }
        }

        public static void LinqSelectMany()
        {
            using (employeeEntities context = new employeeEntities())
            {
                List<student> studList = context.students.ToList();
                
            }
        }

        public static void LinqOrderBy()
        {
            using (employeeEntities context = new employeeEntities())
            {
                List<student> stud = context.students.ToList();
                var stuvar = from s in stud
                    orderby s.name
                    select s;
                foreach (var i in stuvar)
                {
                    Console.WriteLine(i.name, i.roll);
                }
            }
        }

        public static void LinqMultiplejoins()
        {
            using (employeeEntities context = new employeeEntities())
            {
                List<student> studlist = context.students.ToList();

                var a = (from tbl in studlist
                    join tbl2 in context.tblUsers.ToList()
                        on tbl.roll equals tbl2.ID
                    where tbl.roll == 1
                    select new LinqMethods
                    {
                        RollNumber = tbl.roll,
                        EmployeeName = tbl.name,
                        Email = tbl2.Email
                    }).ToList();
                Console.WriteLine(a);
                Console.ReadLine();
            }
        }
    }
}
