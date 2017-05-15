# SNMP 설정시, 이용시 Tips
## cisco mac-table 수집
mac-table에 대한 OID는 표준 MIB에 정의되어 있다.   
`dot1dTpFdbAddress : .1.3.6.1.2.1.17.4.3` 

다른 vender의 경우는 확인이 필요하지만   
cisco의 경우 장비에 설정한 community로 query 하면 default vlan에 해당하는 table만 응답을 준다.   
즉, 이런 저런 연동 이슈로 default vlan을 사용하지 않는 경우 아무런 값이 나오지 않는다.   
불편하게도 default vlan 이 아닌 vlan의 table을 수집하기 위해서는 community 뒤에 vlan을 명시하여 주어야 한다.   
`[community]@[vlan_id] : ex) public@100`   
이런 방식으로는 community에 지정한 vlan에 해당하는 값만을 수집할 수 있다.

그러므로 장비 전체의 mac-table을 수집하기 위해서는 vlan list 수집이 선행되어야 하고   
장비에 설정된 각각의 vlan에 대해서 반복하여 `dot1dTpFdbAddress`를 수집할 수 밖에 없다.

vlan을 수집할 수 있는 여러 OID가 있지만 아래 두가지가 유용하다. (모두 사설 MIB)   
`BRIDGE-MIB`파일의 `dot1dBasePortIfIndex : .1.3.6.1.2.1.17.1.4.1.2`를 이용하면 index를 수집할 수 있으나   
이 값마저도 @vlan-id 를 명시해야 수집이 가능하므로 이 경우에는 사용할 수 없다.
* `vtpVlanTable : .1.3.6.1.4.1.9.9.46.1.3.1`
    * MIB파일 : `CISCO-VTP-MIB`
    * vstp 에 관련된 정보를 확인할 수 있는 OID. (vlan name, mtu, vlan type 등)
    * table의 key 값인 `vtpVlanIndex : .1.3.6.1.4.1.9.9.46.1.3.1.1.1` 값만을 추출할 수 있으면 이 값을 사용하면 됨.
    * 그렇지 않은 경우 iterate 하는 OID들에서 vlan을 추출해야 함.
* `cbeDot1dVlanTable : .1.3.6.1.4.1.9.9.401.1.3.1`
    * MIB파일 : `CISCO-BRIDGE-EXT-MIB`
    * access-port에 할당되어 있는 vlan의 vlan-id를 return 하는 OID
    * 중복되는 값들이 있고 access port에 할당된 vlan 만 나오며 operational vlan 만 나옴.
    * 하지만 vlan-id 만 추출되므로 python에서는 dictionary를 이용하면 간략하게 vlan-id를 추출하기 편리함.