Welcome to the Excel-and-File-Parsing-with-anotation- wiki!
Hi.
Hello.
This framework works with Excel file format Mtn.tnha second thing you do with Annvtatyvn a correct model and related marks and Framvvrk delivered to you.



package test;

    import ir.bmi.api.excelParser.annotation.sheet.Sheet;
    import ir.bmi.api.excelParser.annotation.validation.NotNullValidation;

    import java.util.ArrayList;
    import java.util.List;

/**
 * Created by alotfi on 5/24/2016.
 */
  public class MessageExcel {
     @Sheet(name = "test")
     private Header header;
     @Sheet(name = "test1")
     private List<Body> message;

    public MessageExcel() {
        this.header = new Header();
        this.message = new ArrayList<Body>();
    }
//
    public Header getHeader() {
        return header;
    }

    public void setHeader(Header header) {
        this.header = header;
    }

    public List<Body> getMessage() {
        return message;
    }

    public void setMessage(List<Body> message) {
        this.message = message;
    }

    @Override
    public String toString() {
        StringBuilder stringBuilder=new StringBuilder();
        stringBuilder.append(System.getProperty("line.separator"));
        stringBuilder.append("************sheet 1**************");
        stringBuilder.append(System.getProperty("line.separator"));
//        for (Header h : header) {
            stringBuilder.append(header.getName() + "              " + header.getFamily());
            stringBuilder.append(System.getProperty("line.separator"));
//        }
        stringBuilder.append("************sheet2******************");
        stringBuilder.append(System.getProperty("line.separator"));
        for(Body body:message){
            stringBuilder.append(body.getName()+"              "+body.getFamily()+"             "+body.getOld());
            stringBuilder.append(System.getProperty("line.separator"));
        }
       return stringBuilder.toString();

    }
}


after your entity ready you must write this code:

        ParserManager excelManager = ExcelManagerFactory.getExcelParserManager("d:\\Book1.xlsx",MessageExcel.class);
        ResultModel message = excelManager.deSerialize();
        System.out.println(message.getResultModel().toString());

        ParserManager excelManagerSerialize = ExcelManagerFactory.getExcelParserManager("d:\\Book2.xlsx", MessageExcel.class);
        excelManagerSerialize.serialize(message.getResultModel());

