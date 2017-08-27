# 
***
# Welcome to the xls2pojo-maven-plugin wiki!

A plugin that helps generate pojo from data provided in excel sheet, to get started add the following in the plugin section of your pom:

            <plugin>
                <groupId>com.github.pkoli</groupId>
                <artifactId>xls2pojo-maven-plugin</artifactId>
                <version>1.0</version>
                <executions>
                    <execution>
                        <phase>compile</phase>
                        <configuration>
                            <fileName>target/classes/excel.xlsx</fileName>
                        </configuration>
                        <goals>
                            <goal>xls2pojo</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
Where excel.xlsx is the name of the excel file containing the data.

The data required and the order in which the data must be present is as shown below.
![Screenshot](https://drive.google.com/file/d/0B4GXLivB7EX0U2lEeHBTclM1ck0/view)