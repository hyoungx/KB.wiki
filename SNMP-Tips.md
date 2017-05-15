# SNMP 설정시, 이용시 Tips
## cisco mac-table 수집
* mac-table에 대한 OID는 표준 MIB에 정의됨
    * dot1dTpFdbAddress : .1.3.6.1.2.1.17.4.3
* cisco의 경우 장비에 설정한 community로 query 하는 경우 default vlan에 해당하는 table만 수집.
* default vlan 이 아닌 vlan의 table을 수집하기 위해서는 community 뒤에 vlan을 명시
    * [community]@[vlan_id] : ex) public@100
* 그러므로 장비 전체의 mac-table을 수집하기 위해서는 vlan list 수집이 선행되어야 함.
    * vlan을 수집할 수 있는 여러 OID가 있지만 아래 두가지가 유용함 (모두 사설 MIB)
        *  vtpVlanTable : .1.3.6.1.4.1.9.9.46.1.3.1
            * vstp 에 관련된 정보들중에서 vlan을 추려내야 함.
        *  cbeDot1dVlanTable : .1.3.6.1.4.1.9.9.401.1.3.1
            * 중복되는 값들이 있고 operational vlan 만 나오긴 하지만 vlan-id 만 추출됨.